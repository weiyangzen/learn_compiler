# Research: sources/perfetto/src/trace_processor/plugins/structural_tree_partition/tables.py

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/structural_tree_partition/tables.py`
Purpose: generator schema for the returned partition table. Important configuration: SQL name `__intrinsic_structural_tree_partition`, columns `node_id`, optional `parent_node_id`, and `group_key`. Integration role: defines the dataframe/table layout emitted from `Final()`. Risk: naming must stay aligned with macro expectations and comments. Study note: only `parent_node_id` is marked high-perf writable because C++ bulk inserts it.
