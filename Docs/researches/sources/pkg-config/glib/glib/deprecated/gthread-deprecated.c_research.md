# Research: sources/pkg-config/glib/glib/deprecated/gthread-deprecated.c

Source group: `group-007610-6a80f046e071`
Grouped report: `Docs/researches/groups/group-007610-6a80f046e071_research.md`

## `sources/pkg-config/glib/glib/deprecated/gthread-deprecated.c`
- Purpose: implementation of deprecated thread primitives and compatibility wrappers kept after GLib’s modern thread API became automatic/static-initializable.
- Important symbols: exported compatibility globals `g_thread_use_default_impl`, `g_thread_functions_for_glib_use`, `g_thread_gettime`, `g_threads_got_initialized`; deprecated constructors/wrappers like `g_thread_create[_full]`, `g_static_mutex_*`, `g_static_rec_mutex_*`, `g_static_rw_lock_*`, `g_private_new`, `g_static_private_*`, `g_mutex_new/free`, `g_cond_new/free`, `g_cond_timed_wait`.
- Dependencies: modern GLib threading primitives (`GMutex`, `GCond`, `GRecMutex`, `GPrivate`), `GArray`/`GSList`, slices, atomic ops, monotonic/real time helpers, internal thread helpers from `gthreadprivate.h`.
- Integration role: bridges old ABI and semantics onto current implementations; several deprecated structs lazily allocate modern lock objects and keep legacy behavior/macros working.
- Risks: many APIs are no-ops or partially emulated (`g_thread_set_priority`, ignored `bound/priority`, `g_thread_supported()` always true); `GStaticPrivate` reuses numeric indices and depends on deferred cleanup of stale per-thread slots; lock wrappers assume callers obey old lifecycle rules and can still hit undefined behavior if freed while locked/in use.
- Study notes: `g_thread_foreach()` snapshots then rechecks thread membership to avoid iterating dead threads; `g_static_rw_lock` is implemented explicitly with counters/conds and writer preference; timed wait converts legacy `GTimeVal` to monotonic deadlines.
