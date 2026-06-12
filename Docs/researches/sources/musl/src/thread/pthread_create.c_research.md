# Research: sources/musl/src/thread/pthread_create.c

## Purpose
This source file implements thread creation, stack/TLS setup, start trampoline handoff, and pthread bookkeeping.

## Important APIs/data structures
Functions defined here: `dummy_0`, `__tl_lock`, `__tl_unlock`, `__tl_sync`, `__pthread_exit`, `__do_cleanup_push`, `__do_cleanup_pop`, `start`, `start_c11`, `init_file_lock`, `__pthread_create`; weak/compat aliases: `dummy_0 -> __acquire_ptc`, `dummy_0 -> __release_ptc`, `dummy_0 -> __pthread_tsd_run_dtors`, `dummy_0 -> __do_orphaned_stdio_locks`, `dummy_0 -> __dl_thread_cleanup`, `dummy_0 -> __membarrier_init`, `dummy -> __pthread_tsd_size`, `dummy_tsd -> __pthread_tsd_main`, `dummy_file -> __stdin_used`, `dummy_file -> __stdout_used`, `dummy_file -> __stderr_used`, `__pthread_exit -> pthread_exit`; local macros/constants: `_GNU_SOURCE`, `ROUND`; struct types referenced: `__ptcb`, `pthread`, `start_args`; kernel syscalls used: `exit`, `set_robust_list`, `set_tid_address`, `rt_sigprocmask`, `sched_setscheduler`; notable state fields touched include `h`, `tid`, `canceldisable`, `cancelasync`, `result`, `cancelbuf`, `__f`, `__x`, `__next`, `detach_state`.

## Control flow
the main path validates libc-level arguments, issues `syscall`/`__syscall`/`syscall_cp`, then maps negative kernel results through musl errno handling; wait/wake paths use musl futex helpers so callers block only after publishing state visible to other threads; lock-free sections rely on atomic operations and retry loops around shared integer state; mutex-facing code converts public API arguments into musl mutex words before delegating to lock/unlock/timedlock helpers; thread creation paths prepare attributes, stack/TLS metadata, signal masks, and then enter the architecture clone trampoline; loops handle retry, list traversal, parser scanning, or cleanup until the required state transition completes.

## Dependencies
headers: `pthread_impl.h`, `stdio_impl.h`, `libc.h`, `lock.h`, `sys/mman.h`, `string.h`, `stddef.h`; internal/public callees referenced: `__tl_lock`, `__pthread_self`, `__wait`, `__tl_unlock`, `__wake`, `__tl_sync`, `__pthread_exit`, `__pthread_tsd_run_dtors`, `__block_app_sigs`, `__vm_wait`, `__restore_sigs`, `__vm_lock`, `__vm_unlock`, `__do_orphaned_stdio_locks`; Linux syscall ABI for `exit`, `set_robust_list`, `set_tid_address`, `rt_sigprocmask`, `sched_setscheduler`; current thread descriptor from musl TLS; global musl libc state.

## Integration points
integrates with musl pthread/C11 thread headers and the internal pthread descriptor layout; bridges those thread abstractions to Linux kernel synchronization, signal, clone, or timer syscalls; weak aliases preserve ABI names and compatibility entry points.

## Risks
syscall numbers, argument order, and errno conversion must match the target ABI; concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads; signal-mask and async-signal interactions require care; allocation and mapping failures must leave caller-visible state consistent.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; runtime signal: syscall wrapper tests should cover success, `errno`, and edge argument cases; thread tests should exercise uncontended, contended, timed, cancellation, and process-shared variants where applicable.
