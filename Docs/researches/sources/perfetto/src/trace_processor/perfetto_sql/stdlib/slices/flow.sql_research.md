# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/flow.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/flow.sql`
- Purpose: reachability over slice flow edges. Symbol `_slice_following_flow(source_table)` wraps `graph_reachable_weight_bounded_dfs` on `flow(slice_out -> slice_in)`. Integration: efficient alternative to ad hoc following-flow traversal. Risk: only zero-weight DFS reachability is modeled here; semantics depend entirely on `flow` table quality.
