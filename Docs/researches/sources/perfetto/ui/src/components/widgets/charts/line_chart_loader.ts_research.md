# Research: sources/perfetto/ui/src/components/widgets/charts/line_chart_loader.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/line_chart_loader.ts`
- Purpose: SQL-backed loader for line charts with optional series grouping and client-side downsampling.
- Important symbols/config: `SQLLineChartLoader` builds points queries over `_x/_y/_series`; if no series column exists it explicitly selects `NULL AS _series` so parser schema is stable. `downsample()` keeps first/last points and evenly sampled intermediates.
- Dependencies: `ChartSource`/`SQLChartLoader`, `rangeFilters`, TP iterators, line-chart data types.
- Integration role: acquisition/caching layer feeding `LineChart`.
- Risks: downsampling is naive stride sampling in JS after fetch, so it can hide spikes and still transfer all rows. Unlike other loaders, `maxPoints` does not influence generated SQL.
- Study notes: default series name is `yColumn` when no grouping column is configured.
