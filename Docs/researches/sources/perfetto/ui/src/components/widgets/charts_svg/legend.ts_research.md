# Research: sources/perfetto/ui/src/components/widgets/charts_svg/legend.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/charts_svg/legend.ts`
Purpose: Compound legend component for SVG charts with optional value, swatch, hidden styling, and hover/toggle callbacks. Important symbols: `ChartLegend`, `ChartLegend.Entry`, `ChartLegendEntryAttrs`; hidden entries get reduced opacity and struck-through text, and toggleable entries switch to pointer cursor. Dependencies/integration: used by `line_chart_svg.ts`, styled by `chart_svg.scss`, and typed with shared `HTMLAttrs`. Risks/study notes: purely presentational; state management such as hidden-series persistence lives in callers.
