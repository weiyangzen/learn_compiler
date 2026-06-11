# Research: sources/pkg-config/glib/glib/gthread.c

Source group: `group-007623-0c5d3e3fb48a`
Grouped report: `Docs/researches/groups/group-007623-0c5d3e3fb48a_research.md`

## `sources/pkg-config/glib/glib/gthread.c`
Purpose: platform-independent thread runtime built atop the per-OS backends. It implements one-time initialization, `GThread` lifecycle/refcounting, thread self/TLS handling, and processor-count discovery.

Important symbols/configuration:
- Global once state: `g_once_mutex`, `g_once_cond`, `g_once_init_list`.
- Per-thread storage: `g_thread_specific_private = G_PRIVATE_INIT (g_thread_cleanup)`.
- Thread creation lock: `G_LOCK_DEFINE_STATIC (g_thread_new)`.
- Main lifecycle APIs: `g_thread_new_internal()`, `g_thread_new()`, `g_thread_try_new()`, `g_thread_join()`, `g_thread_exit()`, `g_thread_self()`.
- One-time init APIs: `g_once_impl()`, `(g_once_init_enter)`, `(g_once_init_leave)`.

Dependencies/integration:
- Uses public synchronization primitives from `gthread.h`, but actual implementations come from `gthread-posix.c`/`gthread-win32.c`.
- Relies on `gthreadprivate.h` for `GRealThread` and system-thread hooks.
- Uses `gtestutils.h` for assertion-style diagnostics/macros.

Risks:
- `g_once_impl()` and `g_once_init_enter()` are lock/cond based; recursive initialization of the same `GOnce`/location will deadlock, as documented.
- `g_thread_exit()` only supports GLib-owned threads (`real->ours`); calling it from foreign threads turns into a fatal error.
- Synthetic `GRealThread` objects created by `g_thread_self()` for main/foreign threads are non-joinable and only safe for identity/TLS use.

Study notes:
- `g_thread_proxy()` uses the `g_thread_new` lock as a publish barrier so the child does not run user code before parent-side fields (`func`, `data`, `name`) are initialized.
- `g_thread_join()` consumes a reference; this is central to GLib’s ownership model for `GThread`.
- `g_get_num_processors()` prefers affinity-aware counts on Windows, then `sysconf(_SC_NPROCESSORS_ONLN)`, then `sysctl(HW_NCPU)`.
