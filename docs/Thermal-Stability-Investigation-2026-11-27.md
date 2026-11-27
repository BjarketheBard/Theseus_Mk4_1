# Theseus thermal stability and probe repeatability — 2026-11-27

**Status:** Investigation in progress. Home Assistant telemetry access restored and verified. No permanent thermal or probing fix has been qualified.

## Problem and initial observations

Theseus experienced inconsistent first-layer adhesion and variable Cartographer Touch repeatability. The enclosure is near a window, and incomplete gasketing and limited chamber instrumentation make it difficult to distinguish thermal gradients, mechanical expansion, probe behavior and nozzle condition. Failures occurred before the new Engineering v1 slicer preset, so the preset alone cannot explain them.

Earlier investigation included nozzle cleaning (cold pull and hot push) and reducing retraction from 0.9 to 0.5 mm. These are historical interventions, not proof of the cause of the current first-layer issue.

## Work performed November 26–27

- Ran repeated Cartographer Touch and Scan accuracy tests at X110 Y110, generally five Touch and ten Scan samples, with 1 mm retraction and 5 mm lift.
- Compared cold-start and warmed behavior. Used a 75°C bed and approximately 145°C nozzle during the morning diagnostic soak.
- Repeated tests without deliberately changing the Touch threshold between sets.
- Reran input shaping with the accelerometer secured. Reported recommendations: X MZV 37.0 Hz (0.3% residual vibration, suggested acceleration ceiling 3100 mm/s²); Y EI 54.6 Hz (0.7%, 4600 mm/s²). Operator reported applying updates; active configuration has not been independently checked. These are shaper smoothing recommendations, not proven mechanical acceleration limits.
- Protected OrcaSlicer profiles before further tuning; see [backup workflow](OrcaSlicer-Backup-Workflow.md).
- Restored access to historical Home Assistant telemetry. Earlier connector calls returned internal errors; after operator intervention, the HA-MCP v2 guide, discovery, live state and recorder history queries succeeded. Exact connector repair and root cause were not supplied. No Home Assistant configuration was modified by the assistant.

## Probe accuracy evidence

Measurements below are transcribed from prior diagnostic console results. Range is maximum minus minimum within a sample set, in mm. Touch and Scan measure different things; their absolute means must not be compared to one another. Absolute means across rehoming or reference resets are not reliable drift measurements.

| Set | Condition | Touch range | Touch mean | Scan range | Scan mean |
| --- | --- | ---: | ---: | ---: | ---: |
| A | Nov 26 evening | 0.034160 | -0.384435 | 0.011261 | 1.974553 |
| B | Further 10-minute soak | 0.024400 | -0.399563 | 0.007939 | 1.949031 |
| C | Nov 27, presumed cold | 0.002440 | -0.470323 | 0.006685 | 1.936310 |
| D | Morning warm-up, possible rehome | 0.017080 | -0.423475 | 0.006103 | 1.979504 |
| E | Further soak | 0.009760 | -0.387851 | 0.009727 | 1.977030 |
| F | Further soak | 0.014640 | -0.378091 | 0.008577 | 1.983856 |
| G | Consecutive Touch | 0.012200 | -0.380531 | — | — |
| H | Consecutive Touch | 0.002440 | -0.384923 | — | — |
| I | Consecutive Touch | 0.007320 | -0.389803 | — | — |
| J | Approximately 05:48–05:49 | 0.002440 | -0.382971 | 0.004259 | 1.985568 |

Set J was the best combined result observed. Touch standard deviation was 0.000976 mm; Scan standard deviation was 0.001219 mm. Six consecutive sets E–J were within a provisional 0.015 mm Touch range criterion. A provisional target of 0.010 mm or less is desirable, but neither number is asserted as a manufacturer acceptance specification. Set C also demonstrated excellent cold Touch repeatability; warming alone is not a sufficient explanation. In sets G–I the individual Touch measurements collectively spanned 0.021960 mm, illustrating that good within-set repeatability does not guarantee a stable reference across sets.

A probe output near set D reported a Z value near 290.97 outside the normal accuracy sequence. Its context is not resolved; inspect the original log if this recurs. Do not treat that line as a normal accuracy sample.

## Home Assistant recorder evidence

November 27, 2026, 05:00–05:50 local EST. Values are the latest reported readings at or before the listed time, not synchronized high-frequency samples.

| Time | Bed °C | Nozzle °C | Cartographer coil °C |
| --- | ---: | ---: | ---: |
| 05:00 | 22.96 | 23.29 | 25.43 |
| 05:10 | 54.31 | 24.27 | 27.44 |
| 05:20 | 75.00 | 144.98 | 38.83 |
| 05:30 | 74.99 | 144.96 | 40.18 |
| 05:40 | 75.01 | 145.07 | 41.31 |
| 05:43 | 74.99 | 145.01 | 41.64 |
| 05:48 | 75.00 | 145.08 | 40.77 |
| 05:50 | 75.00 | 145.02 | 41.45 |

Recorder returned 97 coil, 76 bed, 93 extruder and 4 office-temperature states, with no further pages indicated. Office sensor reported 70.8–70.9°F (approximately 21.6°C), with only four recorded states. Coil ranged from 25.41 to 42.26°C over the window. The bed and nozzle were at their targets by 05:20; the coil continued warming afterward, with fluctuations. The best combined probe set was about 28 minutes after that checkpoint. Actual enclosure air, bed surface distribution, frame and toolhead mount temperatures were not measured. An unchanged room sensor does not rule out local drafts.

A later live telemetry check discovered 54 Theseus sensors, including coil and Cartographer MCU, bed, hotend, print state and host temperatures. During a PETG frame prototype the bed was approximately 60°C, nozzle 235°C, coil 51.94°C and Cartographer MCU 64.68°C. This is a printing condition, not a diagnostic-soak setpoint or a qualified maximum operating temperature. Print completion and adhesion outcome were not established at this checkpoint.

## Findings and uncertainty

**Confirmed:** heater target attainment does not establish thermal equilibrium of the whole machine. Coil temperature continued changing after both heater readings settled. The existing probe/toolhead system can achieve good repeatability, but that repeatability has not been consistent across test conditions.

**Suspected, not confirmed:** thermal gradients and differential expansion, incomplete enclosure seals or window-side drafts, nozzle contamination or ooze, probe/toolhead mounting compliance, and Touch triggering behavior. Coil temperature alone does not explain all observed variation; rehoming may also confound absolute reference comparisons.

Do not claim a proven thermal root cause or that a longer soak has already fixed adhesion. Do not adjust the Touch threshold, add coil compensation, or replace the toolhead solely on these results.

## Next engineering work (priority order)

| Priority | Work | Acceptance evidence |
| --- | --- | --- |
| 1 | Finish front door gaskets; continue enclosure Mk2 side-panel and gasket installation | Consistent closure, no interference with moving parts, documented before/after conditions |
| 2 | Build the V1 perfboard enclosure controller (two PWM fans, one temperature sensor; existing ESP32-C6 design) and expand temperature sensing | Verified fan control, tach feedback where implemented, safe wiring, stable sensor readings and fail-safe behavior |
| 3 | Instrument chamber at bed height near window side, upper chamber, exhaust and ambient outside enclosure; consider a separate toolhead/mount sensor | HA history with verified units, known sensor locations and timestamps; compare gradients, not just mean temperature |
| 4 | Run controlled cold-start heat-soak comparison | Repeat baseline 5-minute versus proposed 15-minute soak, extend to 25–30 minutes if needed; hold all other variables constant and collect multiple runs |
| 5 | Check mechanical repeatability and nozzle condition if variation persists | Dial indicator or equivalent deflection checks, mount and fastener inspection, cleaned nozzle and repeated Touch/Scan tests |
| 6 | Review adaptive mesh thermal compensation only if residual Scan drift is demonstrated | Consult documentation for installed Cartographer version; distinguish Touch homing from Scan mesh behavior before changing calibration |

The existing START_PRINT heat soak was reported as 300 seconds; verify current macro and the actual point from which timing starts. Do not change it permanently before comparing results. Use material-appropriate temperatures and avoid overheating electronics. The 75°C bed/145°C nozzle was the diagnostic condition, not an instruction for every print.

### Proposed controlled test protocol

1. Allow comparable cold-start conditions and record ambient, chamber (when available), bed, nozzle, coil and MCU temperatures.
2. Hold bed/nozzle targets, XY position, probe threshold, sample count, lift/retraction, nozzle cleanliness, enclosure condition, mesh and slicer settings constant. Record all homing/reference resets.
3. Start timing when both heaters reach their targets; compare 5- and 15-minute soak conditions on separate comparable runs. Include 25–30 minutes if data justify it.
4. Collect five-sample Touch and ten-sample Scan results at fixed checkpoints; preserve raw readings, range, mean, standard deviation, timestamps and reference state. Use repeated sets to distinguish within-set repeatability from between-set drift.
5. Print a consistent first-layer coupon with identical filament, surface preparation, bed settings and Z-offset. Record adhesion, uniformity and outcome. Do not change offsets mid-comparison.
6. Correlate exact probe timestamps with HA recorder readings, accounting for sampling intervals. Compare multiple cold starts before choosing the shortest reliably successful soak.

## Open checklist

- [x] Reproduce variable probe repeatability.
- [x] Establish an observed high-repeatability warmed baseline.
- [x] Restore and verify HA live and historical read access.
- [ ] Record the actual HA connector repair steps if available; capture useful error diagnostics on recurrence.
- [ ] Verify active Klipper shaper, START_PRINT and saved Z-offset configuration.
- [ ] Review completed print outcome and document adhesion.
- [ ] Complete gasket and sensor/controller projects.
- [ ] Run controlled soak comparison and quantify repeatability and first-layer outcomes.
- [ ] Decide on permanent macro changes based on measurements.
- [ ] Update this record with the qualified fix, or continue mechanical/probe investigation.

## Evidence handling

This checkpoint combines operator-provided probe console results with read-only HA recorder results. Probe test labels and approximate timing come from session notes, not a complete synchronized raw log. Private addresses, access credentials and unrelated home telemetry are omitted because this repository is public. No printer firmware, macros, Home Assistant automations or live settings are changed by this documentation commit.
