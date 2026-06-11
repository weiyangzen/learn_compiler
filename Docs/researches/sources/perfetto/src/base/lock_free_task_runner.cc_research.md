# Research: sources/perfetto/src/base/lock_free_task_runner.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/lock_free_task_runner.cc`
- Purpose: multi-producer/single-consumer task runner using slab-based lock-free immediate-task queue plus delayed tasks and FD watches.
- Important symbols: `LockFreeTaskRunner`, nested `Slab`, `PostTask`, `Run`, `PopTaskRecursive`, `PostDelayedTask`, FD watch methods, wakeup event, refcount buckets.
- Dependencies: platform polling (`poll`/`WaitForMultipleObjects`), time utilities, watchdog guard, platform handles, atomics, bit helpers.
- Integration role: central async execution primitive intended to accept tasks from other threads while running tasks on a designated thread, also multiplexing delayed tasks and descriptor readiness.
- Risks: concurrency model is subtle; correctness relies on `tail_` recheck plus slab refcount buckets before deletion. Comments explicitly document races around tail replacement and shutdown. Delayed tasks are current-thread-only.
- Study notes: fairness policy pops at most one immediate and one delayed task per loop before polling; UNIX marks watched fds negative while callback task is pending, Windows tracks `pending` in metadata.
