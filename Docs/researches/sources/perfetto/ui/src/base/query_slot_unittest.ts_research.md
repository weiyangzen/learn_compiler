# Research: sources/perfetto/ui/src/base/query_slot_unittest.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/query_slot_unittest.ts`
Purpose: exhaustively specifies queueing, caching, disposal, stale retention, cancellation, and error-path behavior for `QuerySlot`. Important coverage: first/last-wins scheduling, shared executor serialization, `enabled`, `retainOn`, `AsyncDisposable` disposal ordering, explicit `QUERY_CANCELLED`, and cancellation signals. Study note: tests show disposal is scheduled through the same queue to remain ordered with in-flight queries.
