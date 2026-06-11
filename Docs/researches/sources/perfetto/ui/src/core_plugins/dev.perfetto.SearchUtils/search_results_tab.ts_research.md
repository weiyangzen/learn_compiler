# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.SearchUtils/search_results_tab.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.SearchUtils/search_results_tab.ts`
- Purpose: renders current search hits in a `DataGrid` with click-through event selection.
- Important symbols/config: schema defines `id`, `ts`, and `trackUri`; `id` cell becomes an `Anchor` that calls `trace.selection.selectTrackEvent(..., {clearSearch: false, scrollToSelection: true})`.
- Dependencies/integration/risks: depends on `SearchManagerImpl.searchResults/searchText`, `DetailsShell`, and shared datagrid components. Risk: casts `trace.search` to implementation type, so API changes there would break this tab.
