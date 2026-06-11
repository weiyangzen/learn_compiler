# Research: sources/perfetto/ui/src/components/widgets/charts/heatmap.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/heatmap.ts`
- Purpose: categorical heatmap widget with optional rectangular brush selection and highlighted selected cells.
- Important symbols/config: `HeatmapData` uses explicit label arrays plus `[xIndex, yIndex, value]` triples; `HeatmapAttrs.selection` is controlled by label sets, not indices.
- Dependencies: `EChartView`, `extractBrushRect`, axis/grid/brush builders, `SELECTION_COLOR`.
- Integration role: presentation layer for aggregated 2D categorical data from loaders or callers.
- Risks: selection highlighting matches labels, so duplicate labels would be ambiguous. Brush indices are rounded from ECharts coord ranges; edge interactions may select adjacent categories depending on brush geometry.
- Study notes: visual map is vertical and fixed to the right via `grid.right: 80`.
