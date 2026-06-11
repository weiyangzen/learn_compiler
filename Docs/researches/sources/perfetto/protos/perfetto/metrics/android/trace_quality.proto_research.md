# Research: sources/perfetto/protos/perfetto/metrics/android/trace_quality.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/trace_quality.proto`
Purpose: schema for trace “reasonableness” failures rather than performance numbers. Key symbols: `AndroidTraceQualityMetric` with repeated `Failure` entries containing only a failed check name. Dependencies/integration: exposed as `TraceMetrics.android_trace_quality`. Risks/study notes: intentionally sparse, so all semantics live in producer/consumer naming conventions; typo in the comment (“reasonble”) is cosmetic but signals doc-only enforcement.
