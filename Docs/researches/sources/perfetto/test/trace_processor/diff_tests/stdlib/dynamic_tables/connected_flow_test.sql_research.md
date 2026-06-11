# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/dynamic_tables/connected_flow_test.sql

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/dynamic_tables/connected_flow_test.sql`
Purpose: SQL golden query for validating flow traversal dynamic tables.

- Runs three queries over every `slice`: `DIRECTLY_CONNECTED_FLOW(s.id)`, `FOLLOWING_FLOW(s.id)`, and `PRECEDING_FLOW(s.id)`.
- Joins returned IDs back to `slice` twice to expose human-readable `start_name` and `end_name`.
- Combines results with `UNION` and orders by `type`, current slice name, and connected slice names.
- Integration role: converts low-level dynamic-table outputs into a deterministic textual comparison surface.
- Risks: assumes the dynamic tables return `slice_out` and `slice_in` columns with stable semantics.
- Study note: this query is the clearest visible contract for those three flow traversal helpers.
