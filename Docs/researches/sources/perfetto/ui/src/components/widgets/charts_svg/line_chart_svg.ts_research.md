# Research: sources/perfetto/ui/src/components/widgets/charts_svg/line_chart_svg.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/charts_svg/line_chart_svg.ts`
Purpose: Custom SVG line/stacked-area chart with legend toggling, hover emphasis, tooltip, event markers, optional brush selection, grid lines, fixed bounds, and log scaling. Important symbols: `LineChartSvg`, `SeriesPlot`, hover/brush state, `buildSeriesPlots`, `linePath`, `areaPath`; hidden series are keyed by name, stacked mode cumulatively sums y-values by matching x in a `Map`, and tooltip snapping uses series 0 as the reference x domain. Dependencies/integration: consumes `LineChartAttrs/Data/Series`, uses common SVG helpers, `ChartLegend`, `SvgChartFrame`, `ChartTooltip`, and utility helpers from `base`. Risks/study notes: stacked mode assumes aligned x-values across series; hover indexing and tooltip rows can drift if series lengths/x domains differ; hidden-series state is internal and not reset on data identity changes; aggregate/selection behavior is visually rich but implemented imperatively inside SVG events.
