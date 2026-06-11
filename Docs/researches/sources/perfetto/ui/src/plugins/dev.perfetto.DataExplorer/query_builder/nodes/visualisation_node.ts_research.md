# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/visualisation_node.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/visualisation_node.ts`
- Purpose: non-schema-changing visualization/filter node that manages multiple chart configs and shared chart-derived filters, and can emit a filtered structured query for downstream nodes.
- Important symbols: `ChartType`, `BarOrientation`, `ChartConfig`, `generateChartId`, `getDefaultChartLabel`, `VisualisationNodeAttrs {chartConfigs, chartFilters}`; methods for chart CRUD/reordering, filter CRUD, `getChartableColumns`, `nodeDetails`, `nodeSpecificModify`, and `getStructuredQuery` via `createAutoGroupedFiltersProto` + `StructuredQueryBuilder.withFilter`.
- Dependencies: Mithril, `isQuantitativeType`, `SqlValue`, chart/filter helpers from `operations/filter`, UI widgets (`Chip`, `Button`, `Icon`, `Card`, `Popup`), chart picker grid, `NodeIssues`, and query-node/doc/detail helpers.
- Integration role: hybrid UI/query node. Upstream data is visualized in charts; user interactions add filters that modify the downstream query while leaving the output schema intact.
- Risks: validation only checks input presence and source columns, not per-chart config correctness; several methods mutate arrays in place, so external consumers depend on Mithril redraw/onchange timing; filter migration parses string values heuristically, which may reinterpret serialized strings into numbers.
- Study notes: comments document a current single-measure limitation and sketch a planned multi-measure design, making this file a useful roadmap for future chart capability expansion.
