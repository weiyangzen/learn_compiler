# Research: sources/perfetto/ui/src/components/widgets/charts_svg/svg_chart_frame.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/charts_svg/svg_chart_frame.ts`
Purpose: Imperative rendering shell for SVG charts that measures container size, rerenders on resize/update, and swaps loading/empty placeholders. Important symbols: `SvgChartFrameAttrs`, `SvgChartFrame.oncreate/onupdate/onremove`, `draw`; it uses `SimpleResizeObserver` and calls `m.render(container, inner, m.redraw)` so SVG event handlers can trigger global redraws. Dependencies/integration: shared by histogram and line SVG components; relies on `.pf-chart-svg__container` styling and `Spinner`. Risks/study notes: component sidesteps normal Mithril child diffing, so lifecycle correctness depends on explicit redraw plumbing and cleanup; repeated `getBoundingClientRect()` is central to sizing behavior.
