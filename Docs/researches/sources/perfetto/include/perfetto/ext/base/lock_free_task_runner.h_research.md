# Research: sources/perfetto/include/perfetto/ext/base/lock_free_task_runner.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/lock_free_task_runner.h`
Purpose: multi-producer/single-consumer task runner with lock-free immediate task posting. Important symbols/config: `LockFreeTaskRunner`, internal slab queue (`task_runner_internal::Slab`, `kSlabSize = 512`), refcount buckets (`kNumRefcountBuckets = 32`), delayed-task ordering via `FlatSet<DelayedTask>`, FD watch support, and `MaybeLockFreeTaskRunner` feature-select alias. Dependencies/integration: builds on `TaskRunner`, `EventFd`, `UnixTaskRunner` fallback, build flags, and platform-specific polling. Risks/study: concurrency correctness depends on publication via `tasks_written`, slab lifetime protection via bucketed refcounts, and single-consumer assumptions; this header is central for performance-sensitive scheduling and worth reading with the referenced design doc.
