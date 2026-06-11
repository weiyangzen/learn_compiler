# Research: sources/perfetto/src/trace_processor/tables/flow_tables.py

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/flow_tables.py`
Purpose: schema for flow edges connecting slices. Important symbols: single `FLOW_TABLE`, exposed through `WrappingSqlView('flow')`, with `slice_out`, `slice_in`, optional `trace_id`, and optional `arg_set_id`, all read-only post-finalization. Dependencies: both endpoints are `CppTableId(SLICE_TABLE)`. Integration role: provides the relational bridge for async or inferred causal links between slices. Risks/study notes: docs are sparse, including an empty `arg_set_id` description and a typo in `slice_in`; consumers need to rely on column names and join structure more than narrative docs.
