# Research: sources/perfetto/ui/src/base/query_slot.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/query_slot.ts`
Purpose: bridge async query execution into synchronous Mithril render loops with stale-data retention and serialized execution. Important symbols: `SerialTaskQueue`, `QuerySlot<T>`, `QUERY_CANCELLED`, `CancellationSignal`, `retainOn`, `enabled`, async-disposable detection and cleanup. Dependencies/integration: tightly coupled to Mithril via `m.redraw()` and to stable keying via `stringifyJsonWithBigints`; intended for UI panels/tracks sharing temp-table-sensitive backends. Risks/study notes: pending-task replacement is keyed by slot object, not query key; errors are rethrown on next `use()` for the same key; stale comparison is field-by-field JSON-string-based and only intended for JSON-compatible keys.
