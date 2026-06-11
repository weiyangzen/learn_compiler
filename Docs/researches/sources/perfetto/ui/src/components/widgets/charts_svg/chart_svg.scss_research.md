# Research: sources/perfetto/ui/src/components/widgets/charts_svg/chart_svg.scss

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/charts_svg/chart_svg.scss`
Purpose: Shared styling for the custom SVG chart stack, including frame container, legend, tooltip, axes, selection, and brush visuals. Important configuration: `.pf-chart-svg` uses `overflow: clip` and `contain: content` to avoid resize feedback loops; legend position is encoded via modifier classes; tooltip/axis/grid/selection use theme color variables. Dependencies/integration: imported by `charts_svg/common.ts`, thereby applying to all SVG charts. Risks/study notes: right-side legend width is fixed at `140px`; visual consistency depends on external theme variables and currentColor inheritance.
