# Research: sources/perfetto/ui/src/components/widgets/charts/pie_chart.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/pie_chart.ts`
- Purpose: pie/donut chart widget with legend, optional percent labels, and slice click callbacks.
- Important symbols/config: `PieChartAttrs` supports `innerRadiusRatio`, legend position, label display, and value formatting. Non-positive slices are filtered out before rendering.
- Dependencies: `EChartView`, `buildLegendOption`, `buildTooltipOption`, `EChartClickParams`.
- Integration role: categorical proportion visualization for aggregated loader outputs.
- Risks: slices with `value <= 0` silently disappear, which may hide data issues. Empty state depends on post-filtered slices, not raw input.
- Study notes: when legend is on the right, pie center shifts left and radius shrinks to leave space.
