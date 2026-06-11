# Research: sources/perfetto/src/trace_processor/plugins/structural_tree_partition/structural_tree_partition.h

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/structural_tree_partition/structural_tree_partition.h`
Purpose: declares the aggregate function and documents semantics in detail. Important symbols: `StructuralTreePartition`, `kName`, `kArgCount`, `UserData=StringPool`, and namespace-level `RegisterPlugin()`. Integration role: serves both as API contract and algorithm explanation for callers/macros. Risk: dense-group and valid-parent assumptions are performance-driven and not fully enforced by code. Study note: returned table schema in comments uses logical names, while generated table columns use `node_id`, `parent_node_id`, `group_key`.
