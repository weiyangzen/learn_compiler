# Research: sources/pkg-config/glib/glib/gatomic.c

Source group: `group-007611-f4169debe4d7`
Grouped report: `Docs/researches/groups/group-007611-f4169debe4d7_research.md`

## `sources/pkg-config/glib/glib/gatomic.c`
- Implements GLib’s low-level atomic integer/pointer API, with three backends selected at compile time: GCC `__sync_*` lock-free builtins, Win32 `Interlocked*`, or a global `pthread_mutex_t` fallback when `G_ATOMIC_LOCK_FREE` is unset.
- Important symbols: exported function forms such as `(g_atomic_int_get)` and `(g_atomic_pointer_or)` deliberately use parenthesized names so they coexist with macro front-ends from `gatomic.h`; `g_atomic_int_exchange_and_add()` is retained only as a deprecated compatibility wrapper to `g_atomic_int_add()`.
- Dependencies/config: `config.h` drives `G_ATOMIC_LOCK_FREE`, `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_4`, `G_PLATFORM_WIN32`, and `GLIB_SIZEOF_VOID_P`; fallback path depends on `pthread`.
- Integration role: this is explicitly documented as one of the lowest layers of GLib, intended for use by threads, memory allocation, refcounting, and other core subsystems without calling back into higher GLib facilities.
- Risks/study notes: semantics are full barriers only, not acquire/release; mutex fallback is only atomic relative to GLib within one process; Win32 path emulates missing bitwise interlocked ops for older MSVC via CAS loops; mixing direct loads/stores with this API is documented as unsafe.
