# Research: sources/pkg-config/glib/glib/gthreadpool.h

Source group: `group-007623-0c5d3e3fb48a`
Grouped report: `Docs/researches/groups/group-007623-0c5d3e3fb48a_research.md`

## `sources/pkg-config/glib/glib/gthreadpool.h`
Purpose: public API header for GLib thread pools.

Important symbols/configuration:
- Public `GThreadPool` struct exposes only `func`, `user_data`, and `exclusive`; callers must treat it as non-copyable because the real implementation is larger.
- Exported management APIs: `g_thread_pool_new/free/push`, `g_thread_pool_unprocessed`, `g_thread_pool_set_sort_function`, `g_thread_pool_set_max_threads`, thread-count queries, and global idle-thread tuning.

Dependencies/integration:
- Depends only on `gthread.h`.
- Backed by `gthreadpool.c` and, transitively, `GThread`/`GAsyncQueue`.

Risks:
- The public struct is only a prefix of the real implementation; copying or stack-embedding it would be invalid despite the visible fields.
- Global idle-thread controls affect all non-exclusive pools process-wide, not a single pool.

Study notes:
- The header is intentionally minimal; nearly all lifecycle/state semantics live in the `.c` file.
