# Research: sources/perfetto/src/profiling/memory/unwinding.h

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/unwinding.h`
- Purpose: declares raw-register conversion, unwinding entry points, the alloc-record reuse arena, and the threaded worker/delegate interface.
- Important symbols/config: `CreateRegsFromRawData`, `DoUnwind`, `AllocRecordArena`, `UnwindingWorker::Delegate`, `HandoffData`, `ClientData`, `ReadAndUnwindBatchResult`.
- Dependencies/integration: depends on `unwindstack`, `ThreadTaskRunner`, Unix sockets, unwound message types, and wire protocol structures.
- Risks/study notes: public exposure of `ClientData` and `HandleBuffer` is specifically for tests/fuzzers; `thread_task_runner_` is documented as “keep last” because destruction order is part of thread-safety.
