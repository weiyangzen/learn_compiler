# Research: sources/perfetto/ui/src/bigtrace/query/query_history.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/query/query_history.ts`
Sidebar component that renders history split into “Ephemeral” and “Persistent” tabs. `QueryHistoryComponent` delegates caching/loading to `historyStore`, exposes `setHistoryActiveTab`, and renders refresh, loading, error, and empty states via `Tabs`. Integration is mostly UI glue; risk is dependence on global history store rather than props/state isolation.
