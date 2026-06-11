# Research: sources/perfetto/ui/src/components/widgets/charts_svg/histogram_svg.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/charts_svg/histogram_svg.ts`
Purpose: Fully custom SVG histogram with hover tooltip, NULL bucket support, x-range brushing, static selection highlighting, optional log Y scale, and integer label snapping. Important symbols: `HistogramSvg`, internal `HoverState`, `clipId`, `renderChart`, `handleBrushDown/Up`, `handlePointerMove`; slot-index-based brushing preserves behavior across resizes, and NULL is treated as an appended pseudo-bucket with a visual gap. Dependencies/integration: consumes `HistogramAttrs` and `HistogramData`, uses shared SVG utilities, `SvgChartFrame`, `ChartTooltip`, `clamp`, `shortUuid`, and `formatNumber`. Risks/study notes: hit-testing and label thinning are hand-rolled and sensitive to bar width; brushing ignores the NULL slot by clamping to data buckets; log mode clamps non-positive counts to the minimum tick floor rather than surfacing invalid data.
