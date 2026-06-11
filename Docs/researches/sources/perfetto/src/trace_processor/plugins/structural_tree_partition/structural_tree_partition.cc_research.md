# Research: sources/perfetto/src/trace_processor/plugins/structural_tree_partition/structural_tree_partition.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/structural_tree_partition/structural_tree_partition.cc`
Purpose: implements `__intrinsic_structural_tree_partition`, an aggregate that partitions a tree into per-group forests by reconnecting each node to the nearest ancestor with the same group. Important symbols: `Row`, `AggCtx`, `LookupHelper`, `StructuralTreePartition::Step`, and `Final`. Dependencies include generated `StructuralTreePartitionTable`, aggregate context helpers, `StringPool` user data, and dataframe return plumbing. Integration role: low-level tree primitive backing higher-level stdlib macros. Risks: assumes ids are dense enough to index vectors by id/group; no validation that non-root parents actually exist or that the input is acyclic; output row order is DFS/implementation-defined; multiple roots and no root error out. Study notes: algorithm uses counting-sort by `parent_id` plus iterative DFS with per-group ancestor stacks, avoiding recursion.
