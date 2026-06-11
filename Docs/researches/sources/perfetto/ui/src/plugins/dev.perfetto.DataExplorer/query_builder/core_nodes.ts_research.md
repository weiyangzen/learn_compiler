# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/core_nodes.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/core_nodes.ts`
- Purpose: registers the built-in Data Explorer node types and their factory/deserialization behavior in `nodeRegistry`.
- Important symbols/configuration: `registerCoreNodes`, many node registrations keyed by string id, default allowed-children list, and `applyJoinColumnDefaults` post-deserialization helper.
- Dependencies/integration: central integration point for node classes (`SlicesSourceNode`, `TableSourceNode`, `JoinNode`, `MetricsNode`, `VisualisationNode`, `GroupNode`, etc.), icons, `NodeType`, and registry lifecycle hooks (`preCreate`, `deserialize`, `postDeserializeLate`, `deserializeConnections`, `postDeserialize`).
- Behavior: source nodes, modification nodes, multisource nodes, export nodes, and groups each define creation defaults and restoration logic. Special cases include modal table preselection, timeline-derived time range initialization, join-column fixups after import, and group-node reconstruction from inner node ids/external connections.
- Risks: registry wiring is dense and highly stateful; factory defaults must stay aligned with node validation rules. Group deserialization and join post-fixups are particularly fragile because they depend on node graph order and downstream state.
- Study notes: this file is the clearest map of available builder node capabilities and which nodes can legally attach to others via `setDefaultAllowedChildren()`.
