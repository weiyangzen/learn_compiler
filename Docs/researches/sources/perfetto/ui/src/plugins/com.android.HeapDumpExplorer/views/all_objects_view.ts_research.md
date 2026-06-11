# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/all_objects_view.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/all_objects_view.ts`
Purpose: tab view exposing all reachable objects in a SQL-backed `DataGrid`. Important symbols: `buildQuery`, `makeUiSchema`, nav filter helper `applyNavFilter`, `RowCounter`, `SQLDataSource` with `SQL_PREAMBLE`. Dependencies: heap queries via raw SQL over `heap_graph_*`, shared render helpers (`fmtHex`, `shortClassName`, size/count renderers, `colHeader` info strings), navigation callback. Integration role: complements class/overview views by providing a filterable/exportable flat object list with direct drilldown into `object` view. Risks/study notes: nav-driven class filter is one-shot and clears nav param after applying; query joins `_heap_graph_object_tree_aggregation`, so startup cost depends on object-tree materialization.
