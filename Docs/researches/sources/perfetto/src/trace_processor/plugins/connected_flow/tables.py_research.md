# Research: sources/perfetto/src/trace_processor/plugins/connected_flow/tables.py

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/connected_flow/tables.py`
Defines generated `ConnectedFlowTable` with `slice_out`, `slice_in`, optional `trace_id`, and optional `arg_set_id`. Schema is simple and SQL-hidden (`not_exposed_to_sql`), intended as the dataframe shape returned by plugin functions. Risk is keeping row-construction order in `connected_flow.cc` aligned with this schema.
