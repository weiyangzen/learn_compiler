# Research: sources/perfetto/ui/src/components/widgets/charts/scatterplot_loader.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/scatterplot_loader.ts`
Purpose: SQL-backed loader that materializes `ScatterChartData` from trace-processor results, with optional x/y filters, grouping, labels, sizes, and point caps. Important symbols: `SQLScatterChartLoaderOpts`, `ScatterChartLoaderConfig`, `SQLScatterChartLoader.buildQueryConfig`, `parseResult`; it always aliases `_x/_y/_size/_label/_series` so parsing stays uniform even when optional columns are absent. Dependencies/integration: extends `SQLChartLoader`, uses `ChartSource`, `rangeFilters`, `QueryResult.iter`, and outputs the data shape consumed by `scatterplot.ts`. Risks/study notes: default grouped-series name is `''` when `seriesColumn` exists but row value is null; ordering only sorts by `_series`, so point order within a series is source-defined; `maxPoints` delegates sampling behavior to shared SQL loader logic, not visible here.
