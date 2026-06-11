# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/class_tree.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/class_tree.sql`
Purpose: converts the heap graph into a deterministic shortest-path tree from roots, then exposes path-hash and aggregation helper macros. Key symbols: `_heap_graph_object_min_depth_tree`, `_heap_graph_path_hashes`, `_heap_graph_class_tree`, plus `_heap_graph_retained_object_count_agg`, `_heap_graph_retaining_object_count_agg`, `_heap_graph_duplicate_objects_agg`; dependencies are `excluded_refs`, `helpers`, and `graphs.search`. Integration role: this is the core non-dominator treeification path used for path-based class summaries and reference analysis. Risks/study: BFS picks one parent on ties and excludes weak/finalizer-style refs, so it is useful for exploration but not a precise ownership model.
