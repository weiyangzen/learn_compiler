# Research: sources/perfetto/protos/perfetto/metrics/android/monitor_contention_metric.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/monitor_contention_metric.proto`
Purpose: models the full monitor contention graph for a trace rather than a summary. Key symbols: `AndroidMonitorContentionMetric.Node` with parent/child IDs, timestamps, durations, blocking/blocked thread and method context, binder reply context, plus repeated `ThreadStateBreakdown` and `BlockedFunctionBreakdown`. Dependencies/integration: standalone schema referenced from `TraceMetrics` as `android_monitor_contention`; the ID fields make it reconstructable as a graph in downstream tooling. Risks/study notes: field count is already high and semantically dense, so producers/consumers must preserve exact tag numbers; `dur` versus `monotonic_dur` and multiple thread/method name variants are easy to misuse.
