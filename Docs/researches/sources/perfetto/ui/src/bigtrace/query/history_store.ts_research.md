# Research: sources/perfetto/ui/src/bigtrace/query/history_store.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/query/history_store.ts`
Module-level store for query history list state and active history tab. `HistoryStore` debounces refreshes, loads through `queryHistoryStorage.getAllHistory()`, interns entries in `queryStore`, and exposes `formatCompactDate()` plus `setHistoryActiveTab()`. Integration ensures sidebar survives hide/show without re-fetching; risk is global mutable singleton state shared across pages/tests.
