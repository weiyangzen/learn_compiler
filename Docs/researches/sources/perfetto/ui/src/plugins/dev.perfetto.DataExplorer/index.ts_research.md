# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/index.ts

Source group: `group-007589-2b830e17d687`
Grouped report: `Docs/researches/groups/group-007589-2b830e17d687_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/index.ts`
- Purpose: Perfetto plugin entrypoint for Data Explorer. Owns tab state, persistence, permalink integration, page registration, sidebar/menu wiring, and the “Move selection to Data Explorer” command.
- Important symbols: `STORE_VERSION = 2`; persisted type `DataExplorerPersistedState`; plugin class `dev.perfetto.DataExplorer`; tab handlers `handleTabAdd/Close/Change/Rename/Reorder/AddWithState`; persistence helpers `mountPermalinkStore`, `saveToPermalinkStore`, `hydrateTabs`, `tryLoadState`, `loadStateFromSources`.
- Dependencies: Mithril redraw, plugin APIs (`PerfettoPlugin`, `Trace`, `Store`), debounce utility, `SqlModulesPlugin`, `QueryPagePlugin`, `DataExplorer` component, graph serialization/deserialization, recent-graph storage, dashboard registry, dashboard/tab storage helpers, and query-node utilities like `getAllNodes` / `isDashboardNode`.
- Integration role: top-level orchestrator. It decides state-source precedence (permalink, then localStorage, then recent-graph legacy, then empty tab), passes callbacks into `DataExplorer`, and ensures dashboard nodes are stamped with tab `graphId` after hydration so exported sources are correctly namespaced.
- Risks: persistence logic is split across localStorage, permalink store, and recent-graph legacy storage, so subtle divergence is possible. `onDashboardStateChange` only schedules saves; dashboard mutations themselves are not routed through `makeOnStateUpdate`, so graph history and recent-graph behavior intentionally exclude dashboard-only edits. `trace.trash.defer(() => dashboardRegistry.clear())` implies global registry state is shared across plugin lifetime.
- Study notes: `hydrateTabs` contains an important post-deserialize repair step for dashboard nodes because `graphId` is not embedded in raw graph JSON. The lazy `tryLoadState` waits on SQL modules before deserializing, which explains why page render may initially show a loading state.
