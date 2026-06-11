# Research: sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/query_page.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/query_page.ts`
- Purpose: main SQL workbench UI with editor tabs, result panes, history/tables sidebar, SQL formatting, and internal-user SQL Agent affordances.
- Important symbols/config: `QueryEditorTab`, `QueryPageAttrs`, per-tab `dataSources`/`prevQueryResults` caches, lazy `syntaqlite.Engine` loader pointing at `assets/syntaqlite-*.wasm/js`, `formatSql()`, `HIDE_PERFETTO_SQL_AGENT_BANNER_KEY`.
- Dependencies/integration: uses `Editor`, `ResultsTable`, `QueryHistoryComponent`, `TableList`, `SqlModulesPlugin`, `Trace.selection.navigate`, `SplitPanel`, `Tabs`.
- Risks/study notes: formatter engine is cached but never explicitly disposed; SQL Agent links are hardcoded `http://go/...` internal URLs; result pane assumes `dataSource!` is present when success data exists.
