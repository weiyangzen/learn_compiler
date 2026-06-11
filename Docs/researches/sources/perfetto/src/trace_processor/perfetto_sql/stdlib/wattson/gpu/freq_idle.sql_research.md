# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/gpu/freq_idle.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/gpu/freq_idle.sql`
Purpose: reconstructs a normalized GPU state timeline from frequency counters and Mali/PowerVR power-state sources. Important symbols: `_pvr_gpu_power_state` maps textual PVR slices to integer states; `_gapless_gpu_freq` and `_gapless_gpu_power_state` prepend leading NULL regions; `_gpu_power_state` unions Mali and PVR sources; `_gpu_freq_idle` fixes the “freq=0 while still effectively active” case by borrowing adjacent frequency and remapping active-zero to a shallower idle state. Dependencies/integration: relies on Android GPU modules, device GPU-ID mapping, utilities, and interval intersection. Risks/study notes: device selection is driven by `_gpuid_map` and would fail silently for unsupported devices; the frequency correction logic is heuristic and specific to observed driver behavior; the file assumes Mali and PVR sources are mutually exclusive.
