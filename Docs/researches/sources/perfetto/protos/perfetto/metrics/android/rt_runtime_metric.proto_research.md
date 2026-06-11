# Research: sources/perfetto/protos/perfetto/metrics/android/rt_runtime_metric.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/rt_runtime_metric.proto`
Purpose: summarizes long-running real-time task slices. Key symbols: top-level `max_runtime`, `over_5ms_count`, and repeated `RtSlice` entries with thread name, timestamp, and duration for the top offenders. Dependencies/integration: registered as `TraceMetrics.android_rt_runtime`. Risks/study notes: the 5ms threshold is baked into comments rather than schema fields, so threshold changes would require a schema or metric-definition change elsewhere.
