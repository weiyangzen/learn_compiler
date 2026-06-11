# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/graph.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/graph.ts`
- Purpose: main Mithril graph-editor component for Data Explorer query building. It turns `QueryNode` graphs plus layout state into `NodeGraph` nodes/connections, supports docking chains, selection, connection editing, labels, import/export controls, and initial auto-layout/recenter.
- Important symbols: `GraphCallbacks`/`GraphAttrs`; `LayoutMap`; `shouldShowTopPort`, `getInputLabels`, `getRootNodes`, `ensureNodeLayouts`, `buildConnections`; `handleConnect`/`handleConnectionRemove`; serializable `TextLabelData`; `Graph` component state flags (`hasPerformedInitialLayout`, `recenterRequired`, `pendingRecenter`, `previousLoadGeneration`).
- Dependencies: Mithril, shared widgets (`NodeGraph`, menus, buttons), `nodeRegistry`, `graph_utils`, `QueryNode` APIs (`nextNodes`, `primaryInput`, `secondaryInputs`, `validate`, `nodeDetails`), `NodeBox`, `createEditableTextLabels`, `getNodeHue`.
- Integration role: this is the outer orchestration layer between query-builder state and the reusable `NodeGraph` widget. It delegates persistence/state mutation upward via callbacks except for direct graph mutation in `handleConnect`, `handleConnectionRemove`, and docking logic, which modify node links in-place then redraw.
- Risks: mixed state ownership is notable: layouts/selection/labels are callback-driven, but connections mutate graph objects locally; if parent state expects immutable updates, sync bugs are possible. `attrs.nodeLayouts.delete()` in `onDock` mutates a prop directly. `handleConnectionRemove` identifies “secondary input” by value search, which can blur port-specific cases when one parent feeds multiple ports. Recenter timing is subtle and guarded against hidden canvases; regressions here likely cause redraw loops or viewport flashes.
- Study notes: docking is purely a rendering/layout concept: docked single-input successors are omitted from root rendering and represented via `next`; explicit layout presence makes a node “undocked”. Port indexing uses visual port `0` as primary input for single-input nodes and shifts secondary inputs by one.
