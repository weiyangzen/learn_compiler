# Research: sources/perfetto/ui/src/bigtrace/query/query_history_storage.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/query/query_history_storage.ts`
Boundary layer mapping backend history records into UI `QueryExecution`s. `RawQueryExecution`, `isoToEpochMs()`, `QueryHistoryStorage.client()`, `getAllHistory()`, `deleteQuery()`, and `fetchFullSql()` are the key pieces; it constructs a fresh `BigtraceQueryClient` each call so endpoint changes are honored. Risks are unschematized backend JSON and duplicated endpoint resolution logic.
