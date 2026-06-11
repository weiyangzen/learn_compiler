# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/metrics_export_modal.ts

Source group: `group-007595-7987addd0a90`
Grouped report: `Docs/researches/groups/group-007595-7987addd0a90_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/metrics_export_modal.ts`
- Purpose: exports a metrics template as textproto and asynchronously renders per-value-column metric results from trace summarization.
- Important symbols/config: `parseMetricBundleForValue(...)`, `MetricResult`, `ResultState`, `showMetricsExportModal(...)`; helpers `getDimensionValue()` and `getMetricValue()` decode `TraceSummary` bundle rows into `DataGrid` schema/rows.
- Dependencies: Mithril, generated `protos`, modal/code snippet/spinner/tabs widgets, `DataGrid`, `traceSummarySpecToText`, `Engine.summarizeTrace`, `getStructuredQueries`, `buildEmbeddedQueryTree`.
- Integration role: builds a self-contained `TraceSummarySpec` embedding the upstream structured query tree, shows modal immediately, then updates per-column tab content as `summarizeTrace` resolves or errors. Supports one result grid per metrics value column.
- Risks/study notes: only the first `metricBundles[0]` is consumed. `Promise.race` timeout does not cancel the engine request; late results are ignored. `getMetricValue()` currently only reads `doubleValue`, so non-double metric outputs would display as `null`. Errors are replicated to every value-column tab.
