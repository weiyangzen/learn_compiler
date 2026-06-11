# Research: sources/perfetto/src/trace_processor/importers/ftrace/gpu_work_period_tracker.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/gpu_work_period_tracker.cc`
- Purpose: parses `gpu_work_period` ftrace payloads into GPU-scoped slices representing work duration and active fraction.
- Important symbols: `ParseGpuWorkPeriodEvent` builds an `android_gpu_work_period` slice track keyed by GPU, GPU id, and UID; computes `duration` from start/end timestamps; stores `active_duration` into `thread_dur` and uses a formatted percentage string as slice name.
- Dependencies/integration: uses `GpuTracker`, `TrackTracker`, `SliceTracker`, `ImportLogsTracker`, slice tables, and pbzero power tracepoint definitions.
- Risks/study notes: negative duration is treated as parser error with structured args; otherwise the code trusts protobuf fields and does not clamp active percentage or verify `active_duration <= duration`.
