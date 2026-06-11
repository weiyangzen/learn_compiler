# Research: sources/perfetto/ui/src/components/widgets/charts_svg/common.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/charts_svg/common.ts`
Purpose: Utility layer for SVG charts: color assignment, numeric formatting, axis range generation, padding/layout estimation, point markers, and shared frame rendering. Important symbols: `chartColorVar`, `defaultFmt`, `rangeWithFixedBounds`, `niceRange`, `logRange`, `computePlotLayout`, `renderPlotFrame`, plus axis constants. Dependencies/integration: used by histogram/line SVG components and imports `chart_svg.scss`; `m` is only needed for vnode-producing helpers. Risks/study notes: text width is estimated crudely (`label.length * 6`), so long/localized labels may mis-measure; `logRange` assumes caller enforces positive data; range helpers special-case degenerate/invalid spans rather than throwing.
