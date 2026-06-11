# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/hierarchy.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/hierarchy.sql`
- Purpose: hierarchy helpers around slice trees. Symbols: `_slice_ancestor_and_self`, `_slice_descendant_and_self`, and `_slice_remove_nulls_and_reparent` macro. Integration: generic utilities reused by stack and viz code. Risks: reparenting logic only preserves closest surviving ancestor based on visible subset; depth recomputation is limited to filtered context.
