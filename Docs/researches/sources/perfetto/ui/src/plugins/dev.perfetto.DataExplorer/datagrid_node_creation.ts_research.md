# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/datagrid_node_creation.ts

Source group: `group-007589-2b830e17d687`
Grouped report: `Docs/researches/groups/group-007589-2b830e17d687_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/datagrid_node_creation.ts`
- Purpose: utility layer for turning datagrid interactions into graph mutations, specifically filter insertion and joinid-driven column expansion.
- Important symbols: `DatagridNodeCreationDeps`; helpers `setFiltersOnNode`, `parseJoinidColumnField`, `findMatchingAddColumnsNode`; exported mutators `addFilter` and `addColumnFromJoinid`.
- Dependencies: graph/node abstractions (`QueryNode`, `NodeType`, `FilterNode`, `AddColumnsNode`), node action creation, `nodeRegistry`, graph rewiring helpers `insertNodeBetween`, `addConnection`, `removeConnection`, and datagrid `Column`/`UIFilter` types.
- Integration role: called from `DataExplorer` callbacks (`onFilterAdd`, `onColumnAdd`) so UI actions can reuse existing adjacent filter/add-columns nodes when possible, or insert new nodes atomically into the graph.
- Risks: `addColumnFromJoinid` mutates graph structure before all failure points are checked. If the `'table'` descriptor or target SQL table is missing, the new `AddColumnsNode` may already be inserted, leaving a partially configured graph. Duplicate-column detection is based only on current `sourceNode.finalCols`, so aliasing or downstream schema changes are not considered.
- Study notes: `parseJoinidColumnField` treats only the first `.` as a separator, so dotted target field names are preserved. `addFilter` intentionally batches graph mutation plus filter initialization into one state update to keep undo history atomic.
