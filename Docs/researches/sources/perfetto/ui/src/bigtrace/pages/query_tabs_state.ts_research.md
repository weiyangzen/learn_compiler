# Research: sources/perfetto/ui/src/bigtrace/pages/query_tabs_state.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/pages/query_tabs_state.ts`
Central state model for query tabs plus localStorage persistence. Important exports are `deriveTitleFromQuery()`, `makeQueryResponse()`, `BigTraceEditorTab`, and `QueryTabsState`; it creates tabs, deduplicates reopen behavior, tracks abort controllers/polling generation, and serializes a reduced tab shape under `bigtraceQueryTabs`. Integration is broad across runner/history/results; risks include ID remapping on restore, partial persistence of error-only result state, and direct mutable tab objects shared everywhere.
