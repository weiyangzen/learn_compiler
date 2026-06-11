# Research: sources/perfetto/protos/perfetto/metrics/android/monitor_contention_agg_metric.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/monitor_contention_agg_metric.proto`
Purpose: defines a compact, process-level rollup for Android monitor contention analysis. Key symbols: `AndroidMonitorContentionAggMetric` and nested `ProcessAggregation`, carrying process name plus total/main-thread contention counts and durations. Dependencies/integration: standalone `proto2` schema in `perfetto.protos`, wired into `TraceMetrics` as `android_monitor_contention_agg` and duplicated in the merged metrics proto. Risks/study notes: duration units are implied rather than encoded in field names, and the schema intentionally drops node/thread detail present in the unaggregated metric.
