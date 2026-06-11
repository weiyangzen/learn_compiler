# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/slices.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/slices.sql`
- Purpose: helper function `slice_is_ancestor`. It checks same-track nesting by comparing `track_id`, `depth`, `ts`, and end times, with explicit support for open-ended `dur = -1`. Integration: small but reusable slice-tree predicate. Risk: purely interval/depth-based, so it assumes well-formed nesting in `slice`.
