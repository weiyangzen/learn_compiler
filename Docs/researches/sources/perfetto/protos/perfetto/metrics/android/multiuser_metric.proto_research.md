# Research: sources/perfetto/protos/perfetto/metrics/android/multiuser_metric.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/multiuser_metric.proto`
Purpose: records metrics for Android multiuser events, specifically user switch behavior. Key symbols: `AndroidMultiuserMetric.EventData` with overall `duration_ms` and repeated per-process `CpuUsage` entries including `user_id`, `process_name`, `cpu_mcycles`, `cpu_percentage`, and a supposedly stable `identifier`. Dependencies/integration: standalone Android metric surfaced through `TraceMetrics.android_multiuser`. Risks/study notes: only a single optional `user_switch` payload is modeled here, so the schema is narrow; `int32` and `float` choices constrain range/precision compared with other metrics.
