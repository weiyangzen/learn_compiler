# Research: sources/perfetto/ui/src/plugins/com.android.AndroidPerfTraceCounters/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidPerfTraceCounters/index.ts`
- Purpose: optional plugin for perf-trace-counter traces, exposing a command to build runtime IPC debug tracks and summary stats for a thread.
- Key symbols: `PERF_TRACE_COUNTERS_PRECONDITION`, command `com.android.AddThreadRuntimeIPCTrack`.
- Dependencies: `QueryPagePlugin`, `addDebugSliceTrack`, `ftrace_event` args like `inst`, `cyc`, `stallbm`, `l3dm`.
- Integration role: only activates when trace metadata indicates `sched_switch_with_ctrs` was collected; then correlates ftrace counters with sched slices for a chosen TID.
- Risks/study notes: precondition checks `trace_config_pbtxt` text rather than validating tables directly; nested correlated subqueries may be expensive on large traces; track title has a typo (`Rutime IPC`).
