# Research: sources/perfetto/ui/src/components/widgets/sql/pivot_table/pivot_table.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/pivot_table/pivot_table.ts`
- Purpose: Mithril UI for displaying client-side pivot trees in a grid with sortable/reorderable pivot and aggregation columns.
- Key symbols: `PivotTable`, dynamic `GridColumn` construction, `renderPivotColumnMenu()`, `renderAggregationColumnMenu()`, and row rendering using `PivotTreeNode.getPivotDisplayStatus()`.
- Integration: consumes `PivotTableState`, `SelectColumnMenu`, shared `Grid` components, and aggregation/pivot ID helpers; supports extra per-row action buttons.
- Risks / study notes: expansion state here is UI-local (`node.collapsed`) and not persisted externally; root-row rendering uses a “Total values” convention in the first pivot column rather than true spanning.
