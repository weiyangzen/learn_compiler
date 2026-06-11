# Research: sources/mold/third-party/tbb/src/tbb/concurrent_monitor.h

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/concurrent_monitor.h`
- Purpose: core wait/notify monitor used by TBB internals; manages a waitset of per-thread nodes and supports single, all, predicate-based, and abort wakeups.
- Important symbols: `circular_doubly_linked_list_with_sentinel`, `wait_node<Context>`, `sleep_node<Context>`, `concurrent_monitor_base<Context>`, concrete `concurrent_monitor`.
- Concurrency model: waiters enter via `prepare_wait`, observe `my_epoch`, then `commit_wait` either sleeps or cancels if an event raced in; `notify*` increments `my_epoch` and removes nodes under `concurrent_monitor_mutex`.
- Dependencies: `concurrent_monitor_mutex.h`, `semaphore.h`, `_exception.h` for `user_abort`, `_aligned_space.h` for in-place semaphore storage, atomic/fence helpers.
- Integration role: foundational blocking primitive for address waiters, bounded queues, and market-level monitors; `Context` lets higher layers filter wakeups by metadata.
- Risks: heavy use of relaxed atomics is only correct because list mutation is lock-serialized and explicit fences are inserted; node lifetime is delicate (`sleep_node` destructor consumes skipped wakeups); `base_list::count` is advisory, not a standalone synchronization source.
- Study notes: predicate waits use `guarded_call` so exceptions cancel the wait before propagating; `notify_relaxed` scans from the back, so wake order is not strict FIFO for predicate-based paths.
