# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_renderers.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_renderers.ts`
- Purpose: chart rendering and loader lifecycle helpers for all supported chart types.
- Important symbols/configuration: `ChartLoaderEntry`, `ChartColumnProvider`, `ChartRenderContext`, `disposeChartLoaders`, `buildLoaderCacheKey`, `createChartLoaders`, `renderChartByType`, plus per-chart renderer functions.
- Dependencies/integration: binds Data Explorer chart configs to SQL-backed chart loaders (`SQLBarChartLoader`, `SQLHistogramLoader`, etc.) and widget components (`BarChart`, `Histogram`, `LineChart`, `Treemap`, `Scorecard`, etc.).
- Behavior: each chart type creates a loader with a `SELECT * FROM ${table}`-style query, then maps config to widget props and filter callbacks. Brush/click handlers feed back into node filters through `clearChartFiltersForColumn`, `setBrushSelection`, and `addRangeFilter`.
- Risks: cache key excludes some runtime options like bin count extras unless supplied by caller; correct disposal is critical to avoid stale subscriptions. Brush conversion heuristics convert numeric-looking labels back to numbers and may be fragile for stringified numeric formats.
- Study notes: `heatmap` coerces unsupported aggregations to `SUM`; `scorecard` defaults to `COUNT_DISTINCT`; duration/timestamp formatting is delegated to `chart_column_formatters`.
