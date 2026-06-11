# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/selection_utils.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/selection_utils.ts`
- Purpose: helper to map a multi-selection set to the primary node whose details panel should be shown.
- Important symbol: `getPrimarySelectedNode(selectedNodeIds, rootNodes)`.
- Dependencies: `QueryNode` and `getAllNodes`.
- Integration role: bridges selection state (`Set<string>`) to concrete graph nodes for detail rendering.
- Risks:
  behavior depends on JS `Set` insertion order; “primary” is not spatial or deterministic beyond insertion history.
  Performs a full `getAllNodes` walk and linear `find` each call.
- Study notes: returns `undefined` when selection is empty or stale IDs no longer exist in the graph.
