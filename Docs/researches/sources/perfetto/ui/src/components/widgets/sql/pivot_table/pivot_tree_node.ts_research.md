# Research: sources/perfetto/ui/src/components/widgets/sql/pivot_table/pivot_tree_node.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/pivot_table/pivot_tree_node.ts`
- Purpose: client-side hierarchical pivot tree structure with aggregation rollups, expansion state, sorting, and filter derivation.
- Key symbols: `PivotTreeNode.buildTree()`, `aggregationValuesSelf`, `aggregationValues`, `listDescendants()`, `copyExpandedState()`, `getFilters()`, and static `compare()`.
- Integration: built from grouped SQL rows produced by `PivotTableState`; feeds `PivotTable` row rendering and “add filter from row” style interactions through generated `StandardFilters`.
- Risks / study notes: nodes with exactly one child are auto-expanded/skipped in listing, which changes visible row count semantics; sorting only compares sibling nodes and depends on aggregation/pivot IDs remaining valid after column edits.
