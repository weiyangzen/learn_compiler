# Research: sources/perfetto/src/trace_processor/importers/proto/android_kernel_wakelocks_module.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/android_kernel_wakelocks_module.cc`
- Purpose: imports kernel wakelock cumulative counters, tracks wakelock metadata by ID, and emits per-name/type counters.
- Key logic: learns ID→metadata mappings from `wakelock()` descriptors, accumulates delta values into `wakelock_last_values`, updates counters in ms-scaled tracks, and increments stats for traced error flags and malformed IDs.
- Dependencies/integration: uses sequence-local `AndroidKernelWakelockState`, `EventTracker`, `TrackTracker`, `StatsTracker`, and kernel wakelock error constants.
- Risks/study notes: reused wakelock IDs are treated as stats-worthy anomalies and skipped; missing names in a packet are held constant; counter pushes multiply by `1e6`, converting ms to ns-like units while blueprint unit remains `"ms"`.
