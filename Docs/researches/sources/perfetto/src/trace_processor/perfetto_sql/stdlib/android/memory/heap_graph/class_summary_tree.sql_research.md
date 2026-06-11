# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/class_summary_tree.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_graph/class_summary_tree.sql`
Purpose: computes cumulative object counts/sizes on top of `_heap_graph_class_tree`. Key symbols: `_heap_graph_class_tree_cumulatives`, `android_heap_graph_class_summary_tree`; dependencies are `android.memory.heap_graph.class_tree` and `graphs.scan`. Integration role: turns the class tree into a flamegraph-like summary with self and cumulative metrics per path node. Risks/study: cumulative metrics are only as stable as the underlying shortest-path class tree and can obscure multi-parent retention structures.
