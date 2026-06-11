# Research: sources/perfetto/protos/perfetto/metrics/android/thread_time_in_state_metric.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/thread_time_in_state_metric.proto`
Purpose: captures time-in-state style CPU/runtime/power attribution by process, thread, and core type. Key symbols: `MetricsByCoreType`, `Thread`, and `Process`, the latter importing `AndroidProcessMetadata`. Dependencies/integration: imports `process_metadata.proto`, but this file is not imported by the visible `metrics.proto`, which instead reserves the old `AndroidThreadTimeInStateMetric` slot. Risks/study notes: visible wiring suggests this schema may be legacy, detached, or consumed elsewhere; if reintroduced, compatibility with the reserved root field would need careful handling.
