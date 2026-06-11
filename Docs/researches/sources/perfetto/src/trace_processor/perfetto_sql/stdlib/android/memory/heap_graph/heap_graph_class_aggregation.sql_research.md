# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/heap_graph_class_aggregation.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/heap_graph_class_aggregation.sql`
Purpose: aggregates heap-graph statistics per class, including dominated-set metrics. Key symbols: `_partition_tree_super_root_fn`, `_is_libcore_or_array`, `_heap_graph_dominator_tree_for_partition`, `_heap_object_marked_for_dominated_stats`, `android_heap_graph_class_aggregation`; dependencies are `android.memory.heap_graph.dominator_tree` and `graphs.partition`. Integration role: offers a per-class breakdown combining object counts, self/native sizes, reachability, and selected dominated-subtree totals. Risks/study: dominated metrics are not naively summed across all instances; partitioning marks only structural representatives to avoid double counting, which is worth understanding before interpretation.
