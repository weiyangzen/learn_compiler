# Research: sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/metricUtils.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/metricUtils.ts`
Purpose: shared typing and utility layer for all Android perf metric handlers. Key symbols: metric data interfaces, `JankType`, `MetricHandler`, `MetricHandlerMatch`, and `expandProcessName()`. Dependencies/integration: every handler imports these types/utilities; `expandProcessName()` normalizes abbreviated process tokens like `systemui`, `launcher`, `surfaceflinger`. Risks/study notes: substring-based expansion is broad and may overmatch; `MetricHandler.addMetricTrack()` is typed as returning `void` even though several implementations are `async`.
