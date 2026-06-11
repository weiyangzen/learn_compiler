# Research: sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/index.ts`
Purpose: plugin entry point that reads regressed metric names from URL hash or omnibox input, precomputes metric prerequisites, and dispatches matching handlers. Key symbols: `getMetricsFromHash()`, `JANK_CUJ_QUERY_PRECONDITIONS`, `callHandlers()`, `getMetricsToShow()`, and `metricDataToJson()`. Dependencies/integration: depends on `AndroidCujsPlugin`, `Wattson`, and `METRIC_HANDLERS`; also registers a trace command. Risks/study notes: hash parsing is legacy and regex-based; `callHandlers()` invokes async `addMetricTrack()` methods without awaiting them; dedupe is based only on serialized metric data, not handler identity.
