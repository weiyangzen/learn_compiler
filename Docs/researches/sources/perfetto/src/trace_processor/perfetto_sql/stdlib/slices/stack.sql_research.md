# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/stack.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/stack.sql`
- Purpose: derive stack fingerprints and query slices by stack. Symbols: `slice_with_stack_id`, `ancestor_slice_by_stack`, `descendant_slice_by_stack`; hashing uses names/categories of `_slice_ancestor_and_self`. Integration: SQL-level replacement for prior C++ stack-id support. Risks/study notes: computed on demand and may be slower; hash collisions are possible; stack identity ignores fields other than `category`/`name`.
