# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/flat_slices.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/flat_slices.sql`
- Purpose: materialize `_slice_flattened`, a non-nested projection where the deepest active slice owns each interval. Deps: `slices.with_context`, `intervals.overlap`, `ancestor_slice`, `_intervals_flatten!`, `_intervals_merge_root_and_children!`; indexes on `slice_id` and `ts` support downstream joins. Integration: core utility for self-time and thread-state joins. Risks/study notes: only intervals covered by slices are emitted; correctness assumes properly nested slice trees.
