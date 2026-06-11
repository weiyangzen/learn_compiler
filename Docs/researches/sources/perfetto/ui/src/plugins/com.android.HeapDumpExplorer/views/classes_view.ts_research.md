# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/classes_view.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/classes_view.ts`
Purpose: class aggregation view over reachable objects, with optional “root class” expansion to subclasses. Important symbols/config: stdlib preamble `android.memory.heap_graph.heap_graph_class_aggregation`, `buildQuery`, `applyNavFilter` using `queries.getSubclassNames`, `RowCounter`. Dependencies: SQLDataSource/DataGrid, navigation, shared renderers, subclass query helper. Integration role: high-level class inventory that feeds the object list via clickable class names and supports class-hierarchy drill-in from object detail. Risks/study notes: subclass filter is async and redraw-driven; it depends on dump-scoped class discovery, so absent class rows mean no filter rather than error; standard aggregation table hides per-instance nuance.
