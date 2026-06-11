# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/trees/propagate.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/trees/propagate.sql`
- Purpose: downward BFS-style propagation of derived columns through tree pointers. Symbol: `_tree_propagate_down(tree_ptr, specs...)`, delegated to intrinsic implementation. Integration: enables tree accumulation patterns without writing recursive SQL. Risk: spec parsing is string-based (`'SUM(x) AS y'`), so errors likely surface late/runtime.
