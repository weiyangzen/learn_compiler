# Research: sources/perfetto/ui/src/components/widgets/charts/boxplot.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/boxplot.ts`
- Purpose: boxplot chart component rendering `[min, q1, median, q3, max]` distributions by category.
- Important symbols/config: `BoxplotItem`, `BoxplotData`, `BoxplotAttrs`; `buildBoxplotOption()` supports orientation, value formatting, and grid lines.
- Dependencies: `EChartView`, axis/grid/tooltip builders, `formatNumber`.
- Integration role: pure presentation layer for already-computed boxplot stats.
- Risks: tooltip indexing relies on ECharts’ boxplot `params.value` shape where axis index may be prepended; the formatter defensively falls back across offsets but remains ECharts-shape-sensitive.
- Study notes: value axis uses `scale: true`, intentionally avoiding forced zero-baseline.
