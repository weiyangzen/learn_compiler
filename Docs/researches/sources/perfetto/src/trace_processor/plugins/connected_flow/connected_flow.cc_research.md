# Research: sources/perfetto/src/trace_processor/plugins/connected_flow/connected_flow.cc

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/connected_flow/connected_flow.cc`
Implements connected-flow search via an internal BFS over slices plus optional ancestor/descendant expansion. Important symbols are visit-mode enums, `BFS` queue/`known_slices_` dedupe, `GoByFlow`, `GoToRelatives`, mode-specific traversal in `Cursor::Run`, and optional caching of a prebuilt `FlowGraph` when the flow dataframe is finalized. Risks are no explicit dedupe for `flow_rows_` if reachable through multiple paths, dependence on descendant/ancestor helpers for correctness, and cache invalidation assumptions tied only to `finalized()`.
