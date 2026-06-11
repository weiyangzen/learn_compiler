# Research: sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/fullTraceJankMetricHandler_unittest.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/fullTraceJankMetricHandler_unittest.ts`
Purpose: unit-tests only the metric-name parser for full-trace jank metrics. Key symbols: `validMetricsTest`, `invalidMetricsTest`, and `tester.match(...)` assertions. Dependencies/integration: exercises `pinFullTraceJankInstance` plus `expandProcessName` indirectly via expected outputs. Risks/study notes: no coverage for SQL generation, `addMetricTrack()`, weighted/full-trace behavior differences, or failure paths.
