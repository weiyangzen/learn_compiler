# Research: sources/perfetto/ui/src/components/widgets/charts/heatmap_loader.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/heatmap_loader.ts`
- Purpose: SQL-backed heatmap data loader aggregating a numeric measure by X/Y categorical dimensions.
- Important symbols/config: `SQLHeatmapLoader.use()` computes `_src`, then top X and top Y categories separately by total value, then returns only their intersections; `parseHeatmapResult()` assigns stable indices in first-seen order.
- Dependencies: `QuerySlot`, `sqlAggregateExpr`, TP iterators, `validateColumnName`.
- Integration role: database-side reduction before feeding `HeatmapChart`.
- Risks: top-X and top-Y are chosen independently, so some globally important cells may be dropped if their row/column totals are weaker. Output order is SQL `ORDER BY _x, _y`, not ranking order in `_top_x/_top_y`.
- Study notes: min/max are computed from returned cells only, so visual scale reflects post-limit data, not the full source.
