# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/node_config.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/node_config.ts`
- Purpose: utility for read-only node configs, mainly preview-style rendering such as a group’s inner graph.
- Important symbols: `getNodeHue`, `ConnectedPorts`, `buildReadOnlyNodeConfig`.
- Dependencies: `Node`/`NodePort` types from `nodegraph`, `QueryNode`, `NodeType`, `singleNodeOperation`.
- Integration role: isolates preview-node construction from `graph_utils` to avoid circular imports; recursively docks eligible single-op successors via `next`.
- Risks: secondary input rendering iterates over `qnode.secondaryInputs.connections`, so only connected secondary ports are shown; that is fine for previews but differs from editor behavior which may show one extra empty port. Color mapping is hard-coded by `NodeType`.
- Study notes: connected-port filtering is keyed as `"nodeId:portIndex"`; primary input always occupies port 0 for single-input nodes, preserving index stability for docked children.
