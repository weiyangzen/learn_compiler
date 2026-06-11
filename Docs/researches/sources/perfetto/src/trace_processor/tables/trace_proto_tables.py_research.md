# Research: sources/perfetto/src/trace_processor/tables/trace_proto_tables.py

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/trace_proto_tables.py`
Purpose: experimental schema for inspecting proto field paths and aggregated content sizes. Important symbols: `EXPERIMENTAL_PROTO_PATH_TABLE` captures a path tree with optional args; `EXPERIMENTAL_PROTO_CONTENT_TABLE` stores flattened path strings plus size/count totals. Dependencies: content rows reference path rows; path rows self-reference parents. Integration role: likely supports introspection/debugging of trace proto structure rather than core trace semantics. Risks/study notes: both tables are explicitly experimental or underdocumented, so schema stability and semantic guarantees are weak.
