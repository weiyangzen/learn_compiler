# Research: sources/perfetto/ui/src/components/widgets/charts_svg/tooltip.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/charts_svg/tooltip.ts`
Purpose: Small compound tooltip API specialized for chart usage on top of `CursorTooltip`. Important symbols: `ChartTooltip`, `ChartTooltip.Header`, `ChartTooltip.Row`, `ChartTooltipRowAttrs`; rows can be normal, emphasized, or muted and optionally show a swatch. Dependencies/integration: used by the SVG charts, styled by shared chart CSS, positioned with `PopupPosition.RightStart`. Risks/study notes: tooltip content is presentational only; cursor anchoring behavior is inherited from `CursorTooltip`, not defined here.
