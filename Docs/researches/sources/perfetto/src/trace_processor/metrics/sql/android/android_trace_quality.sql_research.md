# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_trace_quality.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_trace_quality.sql`
Defines a minimal trace-quality check: whether any `sched` slice exceeds one week in duration. `android_trace_quality_failures` computes the boolean failure, and `android_trace_quality_output` serializes only failed checks into `AndroidTraceQualityMetric_Failure`. Integration is a guardrail metric; study note: current scope is intentionally tiny and only validates one obvious corruption case.
