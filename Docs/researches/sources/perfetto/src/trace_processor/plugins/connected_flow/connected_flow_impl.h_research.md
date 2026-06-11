# Research: sources/perfetto/src/trace_processor/plugins/connected_flow/connected_flow_impl.h

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/connected_flow/connected_flow_impl.h`
Defines `FlowGraph` adjacency caches and the `ConnectedFlow` static table-function class. Important implementation contract is `FlowGraph::Build` indexing `slice_out` and `slice_in` row numbers, plus `Cursor` retaining an optional cached graph and a descendant cursor. Risk centers on adjacency vectors mirroring table row order and on memory growth if very large finalized flow tables are cached per cursor lifetime.
