# OrcaSlicer backup and recovery workflow

**Checkpoint:** 2026-11-27 · v0.1 operational baseline (recovery qualification pending).

## Purpose and architecture
Protect Theseus slicer calibration and user presets independently of Klipper configuration backups. Windows PowerShell 5.1 runs four local tools; a local backup remains available even when the NAS is offline. A second scheduled task replicates completed archives to a restricted SMB directory.

```text
OrcaSlicer closes -> Watch-OrcaSlicer.ps1 -> Backup-OrcaSlicer.ps1
                                      -> local ZIP + SHA-256
                                      -> Sync-OrcaSlicerBackups.ps1 -> NAS
Get-OrcaSlicerProfiles.ps1 -> local inventory CSV
```

## Tools and locations
The scripts reside in a local OrcaSlicer-Tools working directory under the operator's home directory. They are not included in this repository checkpoint. The configured local archive root is `D:\Backups\OrcaSlicer`; the NAS root is `\\<NAS>\3D\Backups\OrcaSlicer`. Substitute your own host and paths.

| Tool | Behavior |
| --- | --- |
| `Backup-OrcaSlicer.ps1` | Refuses backup while OrcaSlicer is running; uses an exclusive lock, staging, source/staged file manifests and SHA-256 checks; verifies extracted archive; skips unchanged content relative to the latest valid snapshot; supports `-Force`. |
| `Get-OrcaSlicerProfiles.ps1` | Inventories user machine, filament and process JSON, hashes, account directory, inheritance candidates and parse status; does not modify presets. Candidate inheritance is not effective settings resolution. |
| `Watch-OrcaSlicer.ps1` | Polls every 5 seconds; waits 10 seconds after application exit; invokes backup; retries failed backups after 60 seconds; uses an exclusive watcher lock. |
| `Sync-OrcaSlicerBackups.ps1` | Independently validates local ZIP/checksum pairs, copies through unique temporary files, validates remote hashes, and refuses to overwrite conflicting files. Existing matching pairs are verified rather than recopied. |

Backup root layout: `Snapshots/`, `Milestones/`, `Historical/`, `Configuration/`, `Reports/`, `Logs/`. Only the first four are replication categories. Historical and Configuration are reserved for future work. Logs include `backup.log`, `watcher.log`, and `replication.log`.

Current regular archive scope: `%APPDATA%\OrcaSlicer\user`, `system`, and `printers` (where present). Private application configuration, historical upgrade backups, caches, logs and other application data are not part of the regular backup scope. Treat archives and reports as potentially sensitive; do not publish them.

## Scheduled operation
| Task | Trigger | Execution context |
| --- | --- | --- |
| `OrcaSlicer Profile Backup Watcher` | At user logon; continuous | Interactive user, limited privileges, no execution time limit, single instance |
| `OrcaSlicer Backup Replication` | At logon and every 30 minutes | Interactive user, limited privileges, 10-minute execution limit, single instance |

Both use Windows PowerShell with hidden window, no profile and noninteractive flags. The tasks are not intended to execute while the user is logged out. Replication uses Windows Credential Manager for SMB authentication; passwords are not embedded in scripts or task arguments.

## NAS permissions
The NAS is an OMV/ZFS system. The existing 3D share was made accessible over private, writable SMB; the existing filesystem root of the share was not writable by the SMB account. POSIX ACL operations failed because the dataset has ACL support disabled. No pool-wide ACL or recursive permission changes were necessary.

A root-owned, traversable `Backups` directory was created beneath the 3D share, and `OrcaSlicer` was created with ownership assigned to the authorized SMB account and owner-only mode 0700 (inherited setgid bit observed). Existing share-root permissions and the Manyfold directory were left unchanged. Configure share privileges as well as filesystem permissions. Verify real SMB read/write access using a uniquely named temporary test file and remove only that file afterward.

## Acceptance evidence (2026-11-27)
| Check | Observed result |
| --- | --- |
| Initial preservation | 170-file initial archive retained as snapshot and milestone |
| Regular backup | 190-file archive; staging/extraction checks passed |
| Change detection / forced backup | Unchanged run skipped; forced run produced a matching archive hash |
| Profile inventory | 83 JSON files, 0 parse failures; 49 primary files and 34 supporting files |
| Watcher | Application open/close detected; unchanged backup skipped successfully |
| First NAS replication, 06:23 | 4 copied pairs (3 snapshots, 1 milestone), 0 pending, 0 failed |
| Repeat replication | 0 copied, 4 verified, 0 pending, 0 failed |
| Independent ZIP comparison | All 4 local/remote archive hashes matched |
| Scheduled replication, 06:26 | Completed successfully; 4 verified |
| Task inspection, 06:27 | Replication Ready, result 0, next run 06:56:26; watcher Running, result 267009 (0x41301, task running) |

These results are from operator-provided console output, not independent access to the Windows host. Four archive pairs are not four unique profile states: the milestone duplicates the initial snapshot and the forced backup duplicates the preceding snapshot content.

## Operations and troubleshooting
Run these from Windows PowerShell in the local script directory:
```powershell
.\Backup-OrcaSlicer.ps1
.\Get-OrcaSlicerProfiles.ps1
.\Sync-OrcaSlicerBackups.ps1
Get-ScheduledTask -TaskName 'OrcaSlicer*' | ForEach-Object {
    $info = $_ | Get-ScheduledTaskInfo
    [pscustomobject]@{Task=$_.TaskName; State=$_.State; LastResult=$info.LastTaskResult; NextRun=$info.NextRunTime}
}
Get-Content 'D:\Backups\OrcaSlicer\Logs\replication.log' -Tail 20
```

- Close OrcaSlicer before manual backup. Use `-Force` only when intentional.
- If SMB is unavailable, leave local backups intact and inspect the replication log; retry when the NAS returns.
- If a checksum is missing or differs, investigate the source and destination; do not overwrite a conflicting archive or fabricate a checksum.
- If SMB listing works but writes fail, inspect share privileges and targeted filesystem ownership on the NAS. Linux commands belong in the NAS SSH session, not Windows PowerShell.
- Credential Manager stores the SMB credential under the host address used by the UNC path. Verify fresh-session access after next login; do not put passwords on command lines.

## Recovery and known limitations
Recovery has not yet been qualified. To test safely, choose a ZIP with its sidecar, verify SHA-256 against the recorded digest, extract to a new isolated directory outside the live OrcaSlicer profile tree, inspect expected paths and parse JSON. Test actual import or restoration separately with OrcaSlicer closed, a fresh safety backup, and explicit operator approval. Do not overwrite live profiles during the initial test.

- [x] Local backup and manual NAS replication
- [x] First scheduled replication and task-state inspection
- [ ] Observe a real preset change producing a new automatic snapshot and replicated copy
- [ ] Verify fresh-login task startup and stored SMB authentication
- [ ] Observe recurring replication and recovery after NAS unavailability
- [ ] Test conflicting archive, interrupted transfer and missing-sidecar behavior
- [ ] Qualify isolated extraction and actual recovery
- [ ] Preserve historical upgrade backups and private configuration separately
- [ ] Version-control the scripts in an appropriate repository without secrets or backup data
- [ ] Implement effective inherited settings comparison

Change detection is against the latest archive, not global deduplication. Very short application sessions can evade polling; source manifest checks reduce but do not eliminate races. ZIP and sidecar publication is not an atomic pair. Interrupted transfers can leave partial files. Replication is append-only by script convention, not immutable storage; the SMB account can modify its files. Retention, off-site copies and NAS snapshot protection are not qualified. The current design should not be described as a full disaster recovery solution.

## Repository boundary
This is documentation only. No Klipper configuration, live slicer profiles, backup archives, credential material, private host addresses or personal account identifiers are included.
