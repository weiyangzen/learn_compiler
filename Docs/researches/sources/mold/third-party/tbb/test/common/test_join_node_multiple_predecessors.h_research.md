# Research: sources/mold/third-party/tbb/test/common/test_join_node_multiple_predecessors.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/test_join_node_multiple_predecessors.h`
Specialized regression helper for `join_node` behavior with multiple predecessor rewiring. `twist_join_connections` deliberately creates and removes edges in a tricky order, `connect_join_via_make_edge` and preview-only `*_via_follows/precedes` build alternative graph constructions, and `run_and_check`/`test` verify message production before and after edge removal. Integration role is narrow but important: it targets edge bookkeeping correctness, especially around port-0 overloads.
