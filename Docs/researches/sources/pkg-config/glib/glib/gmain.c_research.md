# Research: sources/pkg-config/glib/glib/gmain.c

Source group: `group-007616-85fd725b4fe1`
Grouped report: `Docs/researches/groups/group-007616-85fd725b4fe1_research.md`

## `sources/pkg-config/glib/glib/gmain.c`
- **Purpose:** Core implementation of GLib’s event loop, source lifecycle, polling, timeouts, idles, child watches, thread-default contexts, and worker-context-based UNIX signal dispatch.
- **Important symbols:** Internal structs `GMainContext`, `GMainLoop`, `GSourcePrivate`, `GTimeoutSource`, `GChildWatchSource`, `GUnixSignalWatchSource`, `GPollRec`, `GMainDispatch`; source flags `G_SOURCE_READY`, `G_SOURCE_CAN_RECURSE`, `G_SOURCE_BLOCKED`; public source vtables `g_timeout_funcs`, `g_child_watch_funcs`, `g_idle_funcs`, `g_unix_signal_funcs`.
- **Dependencies/integration:** Pulls in broad GLib infrastructure: threading (`GMutex`, `GCond`, `GPrivate`, `g_thread_*`), collections (`GList`, `GSList`, `GPtrArray`, `GHashTable`, `GQueue`), poll abstraction (`GPollFD`, `g_poll`), wakeup primitive (`GWakeup`), OS APIs (`poll`, `clock_gettime`, `waitpid`, Windows handles/timers). Public API surface is declared in `gmain.h`.
- **Integration role:** This is the scheduler behind `g_main_context_iteration()`, `g_main_loop_run()`, `g_idle_add()`, `g_timeout_add()`, `g_child_watch_add()`, and custom `GSource` implementations. It also hosts a global worker context/thread used to translate async UNIX signals into normal source wakeups.
- **Risks:** Concurrency and lock ordering are central: many helpers require the context lock, and callbacks temporarily drop it. Recursive prepare/check calls are explicitly warned against. Source IDs handle overflow with a hash set fallback. UNIX child watching is sensitive to outside `waitpid()` use; the header comment also states the main loop is incompatible with `fork()` without `exec()`/`exit()`.
- **Study notes:** Read in layers: source attach/destroy/refcounting; prepare/query/check/dispatch cycle; built-in source types; platform branches. `ready_time` support and `g_source_add_unix_fd()` are newer-style mechanisms that reduce dependence on legacy `poll_fds`.
