# Research: sources/perfetto/ui/src/bigtrace/query/query_history_item.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/query/query_history_item.ts`
Renders one history row with open/delete actions, metadata, optional materialized-table band, and expandable/clamped SQL preview. Important symbols are `OpenQueryFn`, `ClampedQuery`, `makeFullSqlExpander()`, and `renderHistoryItem()`; first expansion lazily upgrades clipped SQL via `queryHistoryStorage.fetchFullSql()` and patches `queryStore`. Risks include module-global fetched-SQL cache, mutable instance-local expand state, and delete flow depending on modal-side local confirmation flags.
