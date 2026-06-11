# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_rt_runtime.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_rt_runtime.sql`
Extracts realtime scheduler slices (`priority < 100`) from `sched_slice`, joins thread/process names, sorts by duration, and emits a compact `AndroidRtRuntimeMetric`. Important symbols are `rt_runtime_all` and `android_rt_runtime_output`, with final fields `max_runtime`, `over_5ms_count`, and the top 10 longest slices. Integration is a targeted RT-latency summary; risks/study notes: the metric only reports `thread.name` (`tname`), not process identity, and its thresholding/ordering are fixed in SQL.
