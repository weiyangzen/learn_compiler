# Research: sources/perfetto/ui/src/plugins/dev.perfetto.CriticalPath/index.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.CriticalPath/index.ts`
- Purpose: developer plugin that exposes critical-path analysis commands over selected thread-state data or area selections, producing debug slice tracks or query tabs.
- Important symbols: command IDs including exported `CRITICAL_PATH_CMD` and `CRITICAL_PATH_LITE_CMD`; helper functions `getFirstUtidOfSelectionOrVisibleWindow`, `getThreadInfoForUtidOrSelection`, `getUtid`, and modal error helpers.
- Dependencies/integration: depends on thread info helpers, `addDebugSliceTrack`, selection APIs, `THREAD_STATE_TRACK_KIND`, `QueryPagePlugin`, exposed command constants, and Perfetto SQL modules `sched.thread_executing_span` / `sched.thread_executing_span_with_slice`.
- Behavior: commands either inspect the current selected track event/area or accept an explicit `utid` argument; “lite” versions render thread/process names, full versions render slice names/table names, and pprof version opens a query-results tab.
- Risks: command implementations mix `await` and `.then(...)`, so failures in chained query/add-track paths may be less explicit; `_critical_path_stack` and `_thread_executing_span_critical_path_graph` usage is hard-coded and assumes module APIs stay stable; one query literal includes `"criical_path"` typo, likely intentional only as an internal graph name but worth checking.
- Study notes: this file is mostly command glue around built-in SQL modules rather than implementing critical-path logic itself.
