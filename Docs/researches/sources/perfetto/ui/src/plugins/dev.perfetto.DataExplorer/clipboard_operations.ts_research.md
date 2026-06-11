# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/clipboard_operations.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/clipboard_operations.ts`
- Purpose: copy/paste support for Data Explorer query-builder nodes, including relative layout preservation and restoration of internal connections.
- Important symbols: `ClipboardEntry`, `ClipboardConnection`, `ClipboardResult`; `copySelectedNodes`; `pasteClipboardNodes`.
- Dependencies/integration: depends on `QueryNode` cloning, `getAllNodes`, and `addConnection` from graph utilities. Operates on narrow `CopyableState`/`PastableState` subsets rather than full app state.
- Behavior: copy gathers selected nodes, computes relative positions from the top-left selected node, notes whether each node is docked, and records only connections where both endpoints are selected; paste reclones nodes, offsets undocked layouts by `(50, 50)`, restores saved connections, appends roots, and selects only pasted nodes.
- Risks: pasted nodes are always added to `rootNodes`, so hierarchical/docked parent-child placement is only approximated through missing layout entries; relative positions default to `(0,0)` for nodes without layout, which can collapse multiple docked nodes conceptually.
- Study notes: the logic assumes `QueryNode.clone()` produces fresh IDs; that invariant is tested in the unit file.
