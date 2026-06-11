# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/data_explorer.ts

Source group: `group-007589-2b830e17d687`
Grouped report: `Docs/researches/groups/group-007589-2b830e17d687_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/data_explorer.ts`
- Purpose: main Mithril component for the Data Explorer UI, combining graph-builder tabs, per-tab services, nested dashboard subtabs, keyboard shortcuts, history, import/export, and dashboard persistence callbacks.
- Important symbols: state types `DashboardTabState`, `DataExplorerTab`, `DataExplorerState`; component class `DataExplorer`; service cache `tabServices`; tab-scoped updater pattern `makeOnStateUpdate`; keyboard handlers `handleKeyDown`, `handleUndo`, `handleRedo`; dashboard helpers `addDashboard`, `removeDashboard`, `getDashboardSources`.
- Dependencies: Mithril UI (`m`), tab/button/menu/modal widgets, `SqlModulesPlugin`, graph I/O functions from `graph_io`, graph mutation helpers from `node_crud_operations` and `graph_utils`, `HistoryManager`, `QueryExecutionService`, `CleanupManager`, clipboard helpers, dashboard registry, and `Dashboard`/`Builder` child components.
- Integration role: central coordinator between persisted tab state owned by the plugin and live graph/dashboard interactions. It wires per-tab cleanup/history/query execution into the builder, republishes `graphId` into dashboard nodes, and feeds dashboard views with sources retrieved from `dashboardRegistry`.
- Risks: several mutations happen directly on `tab`/`dashboard` objects (`push`, `splice`, property assignment) before calling redraw/save hooks; correctness depends on Mithril redraws and external debounced persistence rather than immutable state discipline. Keyboard routing uses cached `activeNodeCrudDeps`/`activeGraphIODeps`, so inactive/initial states depend on correct render timing.
- Study notes: the `renderTabContent` path is the core execution path. The comment about using `makeOnStateUpdate(tab.id)` to avoid async cross-tab races is important for understanding why updates are tab-bound instead of using only the active tab pointer.
