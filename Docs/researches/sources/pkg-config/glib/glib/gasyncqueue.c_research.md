# Research: sources/pkg-config/glib/glib/gasyncqueue.c

Source group: `group-007610-6a80f046e071`
Grouped report: `Docs/researches/groups/group-007610-6a80f046e071_research.md`

## `sources/pkg-config/glib/glib/gasyncqueue.c`
- Purpose: thread-safe asynchronous queue built on `GQueue`, with internal locking/condition variable and atomic refcounting.
- Important symbols: `_GAsyncQueue` fields (`GMutex`, `GCond`, `GQueue`, `item_free_func`, `waiting_threads`, `ref_count`); blocking pop core in `g_async_queue_pop_intern_unlocked()`; sorted insertion/sort using `SortData` and inverted compare wrapper; deprecated compatibility APIs `g_async_queue_ref_unlocked`, `g_async_queue_unref_and_unlock`, `g_async_queue_timed_pop[_unlocked]`.
- Dependencies: modern GLib threading primitives, `GQueue`, monotonic/real time helpers, deprecated `GTimeVal` via `deprecated/gthread.h`.
- Integration role: foundational producer/consumer primitive for multithreaded GLib code; private helper `_g_async_queue_get_mutex()` exposes its lock to internal users.
- Risks: queue forbids pushing `NULL`, so `NULL` is reserved as “no item/timeout”; `length` semantics are non-intuitive because it subtracts waiting threads; destruction asserts `waiting_threads == 0`, so callers must not drop the last reference while consumers are blocked.
- Study notes: enqueue uses `push_head` and dequeue uses `pop_tail`, preserving FIFO order; timeout APIs use monotonic deadlines for robustness against wall-clock changes.
