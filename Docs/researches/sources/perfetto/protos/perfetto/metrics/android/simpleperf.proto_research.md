# Research: sources/perfetto/protos/perfetto/metrics/android/simpleperf.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/simpleperf.proto`
Purpose: stores metrics derived from `simpleperf`-generated atrace events. Key symbols: `urgent_ratio`; repeated `PerfEventMetric` entries grouped by event name, then by `Process`, then per-`Thread`, each with totals. Dependencies/integration: exposed as `TraceMetrics.android_simpleperf`. Risks/study notes: uses `double` for totals/counters, which is flexible but loses integer semantics; event/process/thread totals depend on producer-side aggregation consistency.
