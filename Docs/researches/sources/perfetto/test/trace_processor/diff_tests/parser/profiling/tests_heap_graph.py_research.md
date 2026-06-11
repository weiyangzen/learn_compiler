# Research: sources/perfetto/test/trace_processor/diff_tests/parser/profiling/tests_heap_graph.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/profiling/tests_heap_graph.py`
- Purpose: dedicated heap-graph parser tests for object/class/reference tables, flamegraphs, bitmap fields, root ordering, superclass links, native size, and runtime-internal edges.
- Important symbols: `ProfilingHeapGraph(TestSuite)`, repeated `experimental_flamegraph('graph', ...)`, joins across `heap_graph_object/class/reference/primitive/object_data`.
- Dependencies/integration: uses many local textproto fixtures and one large system-server trace to validate both parser tables and stdlib-facing flamegraph behavior.
- Risks/study notes: strong coverage of deobfuscation, duplicate roots, multi-location class names, interleaving across UPIDs, and synthetic reference creation for `runtime_internal_object_id`.
