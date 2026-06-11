# Research: sources/pkg-config/glib/glib/gthread-win32.c

Source group: `group-007623-0c5d3e3fb48a`
Grouped report: `Docs/researches/groups/group-007623-0c5d3e3fb48a_research.md`

## `sources/pkg-config/glib/glib/gthread-win32.c`
Purpose: Windows backend for GLib threading primitives, supporting both native Vista+ SRWLock/CONDITION_VARIABLE APIs and an XP-era emulation path.

Important symbols/configuration:
- Dispatch table `GThreadImplVtable` abstracts native vs emulated lock/cond operations.
- Public primitive implementations (`g_mutex_*`, `g_rw_lock_*`, `g_cond_*`) are mostly thin wrappers through the vtable.
- Recursive mutexes use `CRITICAL_SECTION` with lazy allocation.
- TLS support uses `TlsAlloc` and a destructor list (`GPrivateDestructor`) to emulate POSIX-style TLS cleanup.
- XP compatibility layer provides `GThreadSRWLock`, `GThreadXpCONDITION_VARIABLE`, `GThreadXpWaiter`, and initialization via `g_thread_xp_init()`.
- Thread backend hooks: `_beginthreadex` thread creation, `WaitForSingleObject` join, `_endthreadex` exit.

Dependencies/integration:
- Integrates with `gthread.c` through `g_system_thread_*` hooks.
- Depends on `windows.h`, CRT threading APIs, and GLib support like `g_slice`, `g_win32_error_message`, `g_get_monotonic_time`.

Risks:
- `g_thread_abort()` passes `strerror(status)` and `function` in reverse order relative to the format string, so diagnostics are misleading.
- `g_cond_wait()` ignores the boolean return value from `SleepConditionVariableSRW`; failures on the native path would be silent.
- XP emulation relies on comments about weak barrier requirements and `volatile`/Interlocked patterns; correctness is tightly coupled to old Windows memory-model assumptions.
- `g_system_thread_set_name()` is a stub (`FIXME`), so thread names are not propagated on Windows in this snapshot.

Study notes:
- The ABI trick is that `GMutex`, `GRWLock`, and `GCond` are pointer-sized opaque storage, matching SRWLock/CONDITION_VARIABLE layout closely enough for zero-init use.
- `g_thread_win32_thread_detach()` explicitly replays TLS destructors until no non-NULL values remain, mirroring POSIX destructor iteration rules.
