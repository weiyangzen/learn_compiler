# Research: sources/perfetto/ui/src/components/widgets/charts/treemap.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/treemap.ts`
Purpose: Mithril/ECharts treemap component with optional labels, drill-down, and click callbacks. Important symbols: `TreemapNode/Data`, `TreemapChartAttrs`, `buildTreemapOption`, `convertNodes`, `computeTotal`, `buildTreemapEventHandlers`; parent nodes with `value === 0` derive area from children. Dependencies/integration: uses `EChartView`, `buildTooltipOption`, `formatNumber`; click resolution maps ECharts `name` back to original nodes via `buildNodeMap`. Risks/study notes: name-based click lookup is ambiguous on duplicate names and first occurrence wins; tooltip percentages are computed against top-level total from recursive sums, not necessarily the currently drilled subtree.
