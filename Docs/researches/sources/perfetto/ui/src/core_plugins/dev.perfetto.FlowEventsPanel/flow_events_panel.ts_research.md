# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.FlowEventsPanel/flow_events_panel.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.FlowEventsPanel/flow_events_panel.ts`
- Purpose: area-selection details panel that summarizes selected flows by category and toggles category visibility.
- Important symbols/config: builds a `Grid` with rows for synthetic `All` plus categories from `getFlowCategories(flow)`; visibility is driven by `flows.visibleCategories` and `ALL_CATEGORIES`.
- Dependencies/integration/risks: depends on `TraceImpl.flows`, selection kind `area`, and grid/checkbox/tooltip widgets. Risks: “All” toggling rewrites all category visibility state imperatively; `isAll` is a numeric sentinel rather than boolean.
