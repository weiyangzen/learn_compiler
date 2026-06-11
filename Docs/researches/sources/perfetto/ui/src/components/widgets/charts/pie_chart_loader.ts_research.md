# Research: sources/perfetto/ui/src/components/widgets/charts/pie_chart_loader.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/pie_chart_loader.ts`
- Purpose: SQL-backed loader for pie chart data with optional top-N-plus-other behavior.
- Important symbols/config: `SQLPieChartLoader.buildQueryConfig()` emits one-dimension aggregated query, toggling `includeOther` whenever `limit` is set.
- Dependencies: `ChartSource`/`SQLChartLoader`, `inFilter`, TP iterators.
- Integration role: server-side aggregation layer for `PieChart`.
- Risks: filter type excludes `null` values unlike bar/sankey helpers here, so NULL-targeted filtering is not supported via config. `'(null)'` normalization has the same collision caveat as other loaders.
- Study notes: “Other” collapsing semantics are inherited entirely from `ChartSource`.
