# Research: sources/perfetto/protos/perfetto/metrics/android/startup_metric.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/startup_metric.proto`
Purpose: this is the richest Android app-startup schema in the subset, modeling timing breakdowns, process metadata, slow-start diagnoses, binder transactions, optimization state, HSC metrics, and contextual system state. Key symbols: `AndroidStartupMetric.Startup`, `ToFirstFrame`, `Slice`, `TaskStateBreakdown`, `SlowStartReason` with enums/threshold payloads, `TraceSliceSectionInfo`, and `TraceThreadSectionInfo`; it imports `AndroidProcessMetadata`. Dependencies/integration: exposed as `TraceMetrics.android_startup` and indirectly referenced by other telemetry/GC/Wattson analyses; many reserved tags show active schema evolution. Risks/study notes: this is effectively a public contract with high compatibility pressure, contains several deprecated/obsolete paths, mixes raw durations with diagnostic metadata, and relies heavily on comments for semantics such as thresholds and source meanings.
