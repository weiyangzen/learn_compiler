# Research: sources/perfetto/src/trace_processor/plugins/tree_functions/tables.py

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/tree_functions/tables.py`
Purpose: generator schema for a generic tree-like table with `node_id` and optional `parent_node_id`. Integration role: shared helper schema for tree-returning functions. Risk: SQL name is `__unused`, implying this is internal generator support rather than a directly exposed table. Study note: very small schema, only parent id gets explicit high-perf write access.
