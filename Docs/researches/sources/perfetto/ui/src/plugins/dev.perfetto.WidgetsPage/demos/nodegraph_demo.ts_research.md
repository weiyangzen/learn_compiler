# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/nodegraph_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/nodegraph_demo.ts`
- Purpose: rich interactive demo for `NodeGraph`, modeling a SQL-builder-like workflow with nodes, docking, connections, labels, multiselect, context menus, undo/redo, and stress testing.
- Important symbols/config: typed node model (`NodeData` union), `NodeGraphStore`, `NODE_CONFIGS`, factory functions (`createTableNode`, etc.), pure renderers per node type, `buildSqlFromNode`, `updateStore` with `immer.produce`, undo/redo history capped by `MAX_HISTORY_DEPTH`, selection tracking, label management, and `NodeGraphDemoAttrs`.
- Dependencies/integration: uses `NodeGraph` types/API, `uuidv4`, `Combobox`, `Checkbox`, `Select`, `TextInput`, menu/popup/button widgets, and shared docs/showcase helpers.
- Integration role: this is effectively a behavioral testbed for the nodegraph API: placement via `graphApi.findPlacementForNode`, port context menus, node docking/undocking, connection edits, invalid-node styling, selection callbacks, and label drag/resize/remove.
- Risks: significant mutable closure state outside Mithril component classes; history stores full graph snapshots and can grow large before trimming. SQL generation is illustrative only and does minimal validation. Cycles are only guarded during SQL traversal, not prevented structurally.
- Study notes: useful patterns include keeping selection outside undo history, splitting `Node` vs child-node rendering for docked chains, and using `nextId` for vertical stacking while separate `connections` handle graph edges.
