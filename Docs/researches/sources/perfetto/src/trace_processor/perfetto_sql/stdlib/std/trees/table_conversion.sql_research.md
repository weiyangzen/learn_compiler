# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/trees/table_conversion.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/trees/table_conversion.sql`
- Purpose: convert between ordinary `(id,parent_id,...)` tables and intrinsic tree pointers. Symbols: `_tree_from_table`, `_tree_to_table`, plus helper macros for projection/binding. Integration: bridge layer required by all tree operations. Risks/study notes: `_tree_to_table` explicitly hardcodes only six passthrough columns (`c4`..`c9`), so wider trees need extension.
