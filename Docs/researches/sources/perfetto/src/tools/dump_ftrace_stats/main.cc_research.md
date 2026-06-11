# Research: sources/perfetto/src/tools/dump_ftrace_stats/main.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/tools/dump_ftrace_stats/main.cc`
Purpose: periodically reads per-CPU ftrace stats and writes counters into `trace_marker` so overruns become visible in traces. Important symbols are `DumpAllCpuStats`, `ExtractInt`, `SetupCtrlCHandler`, and the global `MaybeLockFreeTaskRunner*`; integration role is live kernel-ftrace diagnostics; risks/study notes: it depends on debugfs paths and write permission to `trace_marker`, and it reschedules itself even after repeated open failures.
