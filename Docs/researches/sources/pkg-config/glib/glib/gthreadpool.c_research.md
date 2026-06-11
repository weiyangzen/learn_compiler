# Research: sources/pkg-config/glib/glib/gthreadpool.c

Source group: `group-007623-0c5d3e3fb48a`
Grouped report: `Docs/researches/groups/group-007623-0c5d3e3fb48a_research.md`

## `sources/pkg-config/glib/glib/gthreadpool.c`
Purpose: implementation of GLib thread pools, including per-pool task queues, optional exclusivity, a shared global pool of idle worker threads, and idle-thread retention controls.

Important symbols/configuration:
- Internal struct `GRealThreadPool` extends public `GThreadPool` with `GAsyncQueue *queue`, `GCond cond`, thread counts, run-state flags, and optional sort callback.
- Global idle-pool state: `unused_thread_queue`, `unused_threads`, `max_unused_threads`, `kill_unused_threads`, `max_idle_time`, plus `wakeup_thread_marker`/`wakeup_thread_serial`.
- Core worker flow: `g_thread_pool_thread_proxy()`, `g_thread_pool_wait_for_new_task()`, `g_thread_pool_wait_for_new_pool()`, `g_thread_pool_start_thread()`.
- Public control APIs: create/push/free, max thread adjustments, sort function, and global idle-thread tuning.

Dependencies/integration:
- Built on `GAsyncQueue`, `GCond`, `GThread`, `g_usleep`, atomic ints, and queue-private mutex access (`_g_async_queue_get_mutex()`).
- Uses GLib threading primitives from `gthread.c`/backend files.

Risks:
- Global APIs like `g_thread_pool_set_max_unused_threads()` and `g_thread_pool_set_max_idle_time()` assume `unused_thread_queue` exists; if called before any pool is created, visible code can dereference `NULL`.
- Correctness depends heavily on `GAsyncQueue` length semantics, especially negative lengths representing waiting threads; this is tight internal coupling.
- Shutdown logic is subtle: sentinel stop items (`GUINT_TO_POINTER (1)`) rely on pool state to avoid invoking user callbacks, which makes reasoning about teardown nontrivial.
- Non-exclusive workers can leave a pool after 0.5s idle and re-enter the global queue, so task locality is intentionally weak.

Study notes:
- Exclusive pools eagerly create `max_threads` workers; shared pools create/reuse threads on demand.
- `g_thread_pool_free()` has two axes: `immediate` controls whether queued tasks are abandoned, and `wait_` controls whether the caller blocks for completion.
- Sorting is queue-level only; with multiple workers, execution order is still best-effort.
