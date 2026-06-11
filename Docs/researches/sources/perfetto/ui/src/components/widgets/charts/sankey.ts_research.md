# Research: sources/perfetto/ui/src/components/widgets/charts/sankey.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/sankey.ts`
- Purpose: Sankey chart widget for flow graphs with node click callbacks and theme-aware label coloring.
- Important symbols/config: `SankeyData` consists of `nodes` and weighted `links`; tooltip shows edge percentage relative to total source outflow.
- Dependencies: `EChartView`, `buildTooltipOption`, chart theme colors.
- Integration role: presentation layer for flow data produced by loaders.
- Risks: `SankeyNode.color` exists in the model but is not applied in `buildSankeyOption()`. Node tooltip uses `params.value`, whose meaning depends on ECharts’ sankey aggregation behavior.
- Study notes: layout is frozen with `layoutIterations: 0` and `draggable: false`, favoring deterministic display over iterative refinement.
