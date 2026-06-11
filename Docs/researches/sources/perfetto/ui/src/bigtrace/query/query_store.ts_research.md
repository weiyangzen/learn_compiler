# Research: sources/perfetto/ui/src/bigtrace/query/query_store.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/query/query_store.ts`
Global in-memory store of `QueryExecution` status/metadata keyed by UUID. Important exports are `TERMINAL_STATUSES`, `statusDisplayLabel()`, `formatCompact()`, `QueryExecution`, and `QueryStore`; `mergeInto()` preserves live progress and avoids downgrading longer SQL/error strings from clipped history snapshots. Study note: this is the consistency layer between polling responses and bulk history loads; risk is silent mutable shared state with no event abstraction.
