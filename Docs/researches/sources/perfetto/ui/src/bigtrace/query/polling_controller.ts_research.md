# Research: sources/perfetto/ui/src/bigtrace/query/polling_controller.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/query/polling_controller.ts`
Async poll loop controller for materialized queries. Important methods are `start()`, `stop()`, `dropStaleQueryUuid()`, `applyStatus()`, `maybeAutoFetchProgress()`, and `finalize()`; it uses `pollGeneration` guards, query-store updates, auto-refresh on row growth, and a follow-up `getQueryExecution()` call for timing/error details. Risks: timer-based polling complexity, duplicated redraws, and success/failure finalization split across immediate and deferred code paths.
