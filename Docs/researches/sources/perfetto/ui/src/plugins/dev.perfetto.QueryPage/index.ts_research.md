# Research: sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/index.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/index.ts`
- Purpose: plugin bootstrap/state manager for the SQL query page, query results tab, omnibox mode, persistence, and page/tab registration.
- Important symbols/config: `QUERY_TABS_STORAGE_KEY`, Zod schemas for persisted tabs, `QueryPagePlugin.queryTabPersistenceSetting`, `saveTabsToStorage()/loadTabsFromStorage()`, debounced save, editor tab lifecycle handlers, omnibox `':'` mode, `dev.perfetto.SwitchToQueryMode`.
- Dependencies/integration: depends on `runQueryForQueryTable`, `QueryPage`, `QueryResultsTab`, `ResultsTable`, `queryHistoryStorage`, `SqlModulesPlugin`, `Trace.tabs/pages/sidebar/omnibox/commands`.
- Risks/study notes: persistence is guarded by a setting but uses raw `localStorage`; `onExecute` lacks `try/finally`, so thrown query errors could leave `isLoading=true`; cached `DataSource` is keyed only by response object identity.
