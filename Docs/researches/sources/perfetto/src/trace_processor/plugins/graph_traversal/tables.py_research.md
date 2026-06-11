# Research: sources/perfetto/src/trace_processor/plugins/graph_traversal/tables.py

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/graph_traversal/tables.py`
Defines helper `TreeTable` with `node_id` and optional `parent_node_id`, using `READ_AND_HIGH_PERF_WRITE` access for the optional column. Dependencies are the table generator API. Integration role: common table shape returned by DFS/BFS intrinsics. Risk/study note: SQL name is `__unused`, so this schema is for internal generated C++ dataframe use, not direct table registration.
