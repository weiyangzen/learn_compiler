# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/group_node/inner_graph_preview.ts

Source group: `group-007595-7987addd0a90`
Grouped report: `Docs/researches/groups/group-007595-7987addd0a90_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/group_node/inner_graph_preview.ts`
- Purpose: read-only visualizer for a `GroupNode`’s inner subgraph using the generic `NodeGraph` widget.
- Important symbols/config: local view state `recentered`/`lastInnerNodeCount`; docked-node detection via `singleNodeOperation(...)`; synthetic external input nodes named `__input_${groupPort}`; stable IDs keyed by `groupPort`.
- Dependencies: Mithril, `NodeGraph`, `buildReadOnlyNodeConfig`, `singleNodeOperation`, `GroupNode`.
- Integration role: translates the inner grouped graph plus `externalConnections` into display nodes/connections, preserving port indexing even for docked/single-operation nodes, and auto-recenters once after render.
- Risks/study notes: connection/port calculations are sensitive to `singleNodeOperation` offset rules; incorrect offsets would misalign rendered ports. Preview uses inner node IDs directly, so clone/remap correctness upstream matters for stable visualization.
