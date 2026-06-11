# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/android/heap_graph_tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/heap_graph_tests.py`
- Purpose: stdlib tests for higher-level heap-graph analyses: dominator tree, class aggregation, class summary tree, and heap stats.
- Important symbols: modules `android.memory.heap_graph.dominator_tree`, `.heap_graph_class_aggregation`, `.class_summary_tree`, `.heap_graph_stats`.
- Dependencies/integration: layered on top of heap-graph parser tables from local textproto fixtures.
- Risks/study notes: this file is the clearest view of stdlib heap analysis contracts, especially dominated-size/count propagation and aggregation by type.
