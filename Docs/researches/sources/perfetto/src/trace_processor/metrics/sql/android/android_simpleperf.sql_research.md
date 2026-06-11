# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_simpleperf.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_simpleperf.sql`
Summarizes simpleperf-derived counters and selected SLC urgent-read/write counters into `AndroidSimpleperfMetric`. Key views are `all_qurg2`, `non_zero_qurg2`, `simpleperf_event_raw`, `simpleperf_event_per_process`, `simpleperf_event_metric`, and final `android_simpleperf_output`; dependencies are `counters`, `thread`, `process`, string parsing with `INSTR`/`SUBSTR`, and `AndroidSimpleperfMetric_*` protos. Integration role is event aggregation by event/process/thread plus an `urgent_ratio`; risks/study notes: counter-name parsing assumes the `_tid..._cpu...` layout, `GLOB` approximates a regex in comments, and ratio fields can become `NULL` if source sums are absent.
