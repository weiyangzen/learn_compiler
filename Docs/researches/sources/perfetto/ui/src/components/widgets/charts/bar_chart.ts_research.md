# Research: sources/perfetto/ui/src/components/widgets/charts/bar_chart.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/bar_chart.ts`
- Purpose: Mithril/ECharts bar-chart component supporting single-series and stacked/grouped bars, vertical/horizontal orientation, brush selection, and local aggregation utility.
- Important symbols/config: `BarChartAttrs` covers labels, formatting, colors, log scale, integer ticks, grid lines, brush callbacks, controlled selection, and legend position. `aggregateBarChartData()` groups raw items and applies `ChartAggregation`.
- Dependencies: `EChartView`, chart option builders, brush helpers, `percentile()`.
- Integration role: reusable chart primitive for Perfetto’s generic chart widgets; it delegates async data acquisition to loaders and only handles option/event assembly.
- Risks: stacked mode aligns series by formatted label strings, so formatting collisions can merge distinct raw labels. Brush selection on stacked charts uses flattened unique item labels, not raw axis indices per series. Tooltip customization is minimal for stacked charts.
- Study notes: selection highlighting is implemented by per-item `itemStyle` override using `SELECTION_COLOR`; stacked charts skip this path. Aggregation semantics treat `'ANY'` like `'MIN'` in `aggregate()`.
