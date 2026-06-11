# Research: sources/perfetto/ui/src/components/widgets/charts/bar_chart_loader.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/bar_chart_loader.ts`
- Purpose: SQL-backed loader for bar charts, including optional stacked series.
- Important symbols/config: `SQLBarChartLoader` extends `SQLChartLoader`; `buildQueryConfig()` emits aggregated queries over one dimension plus optional `seriesColumn`; `BarChartLoaderConfig` provides aggregation, top-N limit, and dimension filter.
- Dependencies: `ChartSource`/`SQLChartLoader`, `inFilter`, TP query iteration types.
- Integration role: server-side aggregation/caching layer feeding `BarChart`.
- Risks: stacked parsing assumes `ChartSource` aliases `_dim` and `_dim_1` exactly; changes in aliasing conventions would break it. Null dimension/series values are normalized to literal `'(null)'`, which is user-visible and collapses actual string `'(null)'`.
- Study notes: for stacked results, `items` is intentionally empty and `series` carries all data.
