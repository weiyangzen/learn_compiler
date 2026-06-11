# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/dominators_view.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/dominators_view.ts`
Purpose: root-dominator listing for the active dump with retained and reachable metrics. Important symbols: `buildQuery` over `heap_graph_dominator_tree` roots plus `_heap_graph_object_tree_aggregation`, `makeUiSchema`, `RowCounter`, `SQL_PREAMBLE`. Dependencies: DataGrid SQL widgets, shared render helpers, navigation. Integration role: exposes top GC-root dominators as a stable starting point for object-level investigation. Risks/study notes: only `idom_id IS NULL` entries are shown, so this is a root summary not full tree browsing; correctness depends on preamble-generated dominator structures.
