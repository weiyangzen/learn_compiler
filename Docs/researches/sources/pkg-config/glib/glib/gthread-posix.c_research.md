# Research: sources/pkg-config/glib/glib/gthread-posix.c

Source group: `group-007623-0c5d3e3fb48a`
Grouped report: `Docs/researches/groups/group-007623-0c5d3e3fb48a_research.md`

## `sources/pkg-config/glib/glib/gthread-posix.c`
Purpose: POSIX backend for GLib threading primitives. It implements low-level mutexes, recursive mutexes, RW locks, condition variables, TLS keys, and native thread creation/join/exit on top of `pthread`.

Important symbols/configuration:
- Low-level alloc/init helpers: `g_mutex_impl_new()`, `g_rec_mutex_impl_new()`, `g_rw_lock_impl_new()`, `g_cond_impl_new()`, `g_private_impl_new()`.
- Lazy backend object installation through atomic CAS in `g_mutex_get_impl()`, `g_rec_mutex_get_impl()`, `g_rw_lock_get_impl()`, `g_cond_get_impl()`, `g_private_get_impl()`.
- Thread backend hooks used by `gthread.c`: `g_system_thread_new()`, `g_system_thread_wait()`, `g_system_thread_exit()`, `g_system_thread_set_name()`.
- `GThreadPosix` extends `GRealThread` with `pthread_t`, `joined`, and a `GMutex lock`.

Dependencies/integration:
- Directly uses `pthread_*`, `sched_yield`, `prctl`, `sysconf`, standard libc allocation, and selected GLib utilities in higher-level thread management.
- This is the Unix-side implementation behind public APIs declared in `gthread.h` and orchestrated by `gthread.c`.

Risks:
- In `g_mutex_impl_new()`, the adaptive-mutex path stores `pattr = &attr` where `attr` is block-scoped; that pointer is invalid after the block, so this code path appears unsafe if compiled.
- Error handling is inconsistent: `GMutex`/`GCond` call `g_thread_abort()` on failures, but `GRecMutex`/`GRWLock` helpers often ignore pthread return codes.
- `g_cond_wait_until()` falls back to `pthread_cond_timedwait()` and explicitly “prays” the cond uses a monotonic clock; on platforms without monotonic condvars, wall-clock jumps can break timeout semantics.
- `g_private_impl_free()` exists, but the public model documented in headers says `GPrivate` keys are effectively static lifetime resources.

Study notes:
- The file separates “lowest-level no-GLib-recursion” primitives conceptually, but the thread-creation half does use GLib facilities; the warning mainly applies to mutex/cond/private internals.
- Lazy allocation means statically zero-initialized locks/conds are valid without explicit init, matching the public contract.
