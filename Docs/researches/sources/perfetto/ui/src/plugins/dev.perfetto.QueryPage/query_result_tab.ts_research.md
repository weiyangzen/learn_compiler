# Research: sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/query_result_tab.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/query_result_tab.ts`
- Purpose: ephemeral tab implementation that runs one query on creation and renders its results independently of the full query page.
- Important symbols: `QueryResultsTab`, `loadData()`, `getTitle()` row-count suffix, `isLoading()`.
- Dependencies/integration: uses `runQueryForQueryTable`, `InMemoryDataSource`, `ResultsTable`, `Trace.selection.selectSqlEvent`.
- Risks/study notes: async `loadData()` is fire-and-forget and does not trigger an explicit redraw here; title row count uses `rows.length`, not `totalRowCount`.
