# Research: sources/perfetto/ui/src/components/widgets/charts/scatterplot.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/scatterplot.ts`
Purpose: Mithril/ECharts scatter/bubble chart wrapper that converts `ScatterChartData` into `EChartsCoreOption` and wires optional rectangular brushing. Important symbols: `ScatterChartPoint/Series/Data`, `ScatterChartAttrs`, `Scatterplot`, `buildScatterOption`, `buildScatterEventHandlers`; size values are packed into positional arrays so tooltip and `symbolSize` callbacks can read `[x,y,size,label]`. Dependencies/integration: `EChartView`, `chart_option_builder`, `chart_utils`, `echart_view`; selection highlight is rendered as `markArea` only on series 0, and brush events are normalized via `extractBrushRect`. Risks/study notes: tooltip/size logic depends on stable positional encoding and `null` placeholder insertion; legend defaults to multi-series only; log axes delegate validation to ECharts, so non-positive data handling is not guarded here.
