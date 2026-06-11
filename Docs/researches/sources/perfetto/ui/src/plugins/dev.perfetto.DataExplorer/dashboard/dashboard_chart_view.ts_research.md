# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/dashboard/dashboard_chart_view.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/dashboard/dashboard_chart_view.ts`
- Purpose: renders a single dashboard chart from an exported data source, including on-demand source execution, loader caching, filter-to-SQL translation, and adapter glue for chart widgets.
- Important symbols: `DashboardChartViewAttrs`; internal `DashboardChartAdapter` implementing `ChartColumnProvider`; `ensureLoader`; `buildWhereClause`; exported `createDefaultChartConfig`.
- Dependencies/integration: depends on chart renderer infrastructure (`createChartLoaders`, `renderChartByType`, `disposeChartLoaders`, cache-key builder), dashboard registry types, SQL-type helpers, and source metadata including optional `requestExecution`.
- Behavior: if `source.tableName` is missing, it triggers `requestExecution()` once and shows a loading empty state; for valid sources it builds/caches loaders keyed by table name, chart config, and serialized filters; driver charts intentionally skip applying brush filters to their own SQL.
- Risks: `buildWhereClause` manually escapes single quotes for string equality values but otherwise emits raw identifiers/values, so safety depends on trusted column names and source-generated filter values; cache invalidation is per-chart ID and derived key only; adapter propagates filters across linked sources by column name, which can create surprising coupling if identical names mean different semantics.
- Study notes: this file defines the dashboard’s cross-source brushing semantics as much as its rendering path.
