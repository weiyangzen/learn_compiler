# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/node_crud_operations.ts

Source group: `group-007590-18066662f054`
Grouped report: `Docs/researches/groups/group-007590-18066662f054_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/node_crud_operations.ts`
- Purpose: primary graph-mutation module for adding, inserting, deleting, duplicating, clearing, and reconnecting Data Explorer nodes.
- Important symbols/configuration: `NodeCrudDeps` bundles runtime services (`trace`, `sqlModules`, `onStateUpdate`, optional `cleanupManager`, `initializedNodes`, `nodeActionHandlers`). Helper functions `getPrimaryParent`, `disconnectNodeFromGraph`, and `cleanupExistingNodes` support the public operations.
- Dependencies: heavy reliance on `nodeRegistry` and `graph_utils` (`insertNodeBetween`, `getInputNodeAtPort`, `getAllInputNodes`, `isNodeUndocked`, `findDockedChildren`, `applyUndockLayouts`, `addConnection`, `removeConnection`, `notifyNextNodes`, `captureAllChildConnections`), plus `createDeferredNodeActions` and `singleNodeOperation`.
- Integration role: this is the orchestration layer between node factories/registry and UI state updates. It is responsible not just for rewiring edges, but also preserving renderability via `rootNodes`, layout transfer, docking rules, selection changes, and cleanup of external resources.
- Key behaviors: `addOperationNode` distinguishes dockable single-input operations from multi-source nodes; `addSourceNode` supports `preCreate` returning one node, many nodes, or cancel; `addAndConnectTable` bypasses modal selection; `insertNodeAtPort` rewires an existing input through a newly created node.
- Delete semantics are the most complex part: `deleteNode` and `deleteSelectedNodes` both capture parents/children before disconnection, reconnect only primary-flow edges, intentionally drop deleted secondary-input relationships, promote orphaned children/providers to roots, transfer layouts from deleted docked nodes, and notify affected nodes afterward.
- Risks: `deleteNode` and `deleteSelectedNodes` duplicate substantial rewiring logic, so divergence bugs are likely over time. The code mutates live node objects while also doing state replacement, which is powerful but easy to reason about incorrectly. Several behaviors depend on duck typing (`'primaryInput' in node`, `'secondaryInputs' in toNode`) and on callers supplying a complete `rootNodes` graph. `addSourceNode` does not initialize `context.actions` or `initializedNodes`, unlike `addOperationNode`.
- Study notes: if deletion/reconnection bugs appear, compare the single-node and batched deletion paths first. For insertion bugs, trace the distinction between docked vs undocked children and the `singleNodeOperation` gate.
