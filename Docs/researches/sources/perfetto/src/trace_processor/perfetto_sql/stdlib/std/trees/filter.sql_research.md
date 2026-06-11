# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/trees/filter.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/trees/filter.sql`
- Purpose: tree filtering API over intrinsic tree pointers. Symbols: `_tree_constraint`, `_tree_where`, `_tree_filter`; all delegate to `__intrinsic_tree_*`. Integration: exposes RFC-style filter/reparent operations to SQL callers. Risk/study note: logic is C++-implemented, so SQL-visible validation and explainability are minimal.
