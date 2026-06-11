# Research: sources/perfetto/src/ipc/deferred_unittest.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/ipc/deferred_unittest.cc`
Purpose: unit-tests `perfetto::ipc::Deferred<T>` / `AsyncResult<T>` lifecycle semantics. It validates bind/resolve/reject behavior, RAII auto-reject on destruction, move safety, rebinding, streaming replies via `has_more`, and specialization-to-`DeferredBase` conversion.

Important symbols: `EXPECT_DCHECK` gates death-testing on `PERFETTO_DCHECK_IS_ON()`, `TestMessage` comes from generated proto, and tests exercise `fd`, `success()`, pointer-like access, and `has_more()`. Integration role: this is the contract document for async IPC reply handling used by host/service proxy code. Risks/study notes: semantics are intentionally strict around double resolve/reject and moved-from reuse; streaming depends on final `has_more=false` or scope exit to terminate the callback chain.
