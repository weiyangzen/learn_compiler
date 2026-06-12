# Research: sources/musl/src/time/timer_create.c

## Purpose
This source file creates POSIX timers and hooks kernel timer events into musl notification handling.

## Important APIs/data structures
Functions defined here: `dummy_0`, `timer_handler`, `cleanup_fromsig`, `timer_create`; weak/compat aliases: `dummy_0 -> __pthread_tsd_run_dtors`; struct types referenced: `ksigevent`, `start_args`, `sigevent`, `sigaction`; kernel syscalls used: `rt_sigprocmask`, `timer_delete`, `timer_create`; notable state fields touched include `h`, `cancel`, `cancelbuf`, `canceldisable`, `cancelasync`, `sev`, `sigev_notify_function`, `sigev_value`, `timer_id`, `sem1`.

## Control flow
the main path validates libc-level arguments, issues `syscall`/`__syscall`/`syscall_cp`, then maps negative kernel results through musl errno handling; lock-free sections rely on atomic operations and retry loops around shared integer state; loops handle retry, list traversal, parser scanning, or cleanup until the required state transition completes.

## Dependencies
headers: `time.h`, `setjmp.h`, `limits.h`, `semaphore.h`, `pthread_impl.h`, `atomic.h`; internal/public callees referenced: `timer_handler`, `__pthread_self`, `__pthread_tsd_run_dtors`, `__block_app_sigs`, `__syscall`, `__reset_tls`, `sem_wait`, `sem_post`, `pthread_cleanup_push`, `pthread_cleanup_pop`, `timer_create`, `__libc_sigaction`, `pthread_attr_init`, `pthread_attr_setdetachstate`; Linux syscall ABI for `rt_sigprocmask`, `timer_delete`, `timer_create`; current thread descriptor from musl TLS.

## Integration points
integrates with `<time.h>`/`<sys/time.h>` callers and musl timezone/calendar internals; weak aliases preserve ABI names and compatibility entry points.

## Risks
syscall numbers, argument order, and errno conversion must match the target ABI; time range, integer overflow, and 32-bit versus 64-bit ABI differences are easy regression points; concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads; signal-mask and async-signal interactions require care.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; runtime signal: syscall wrapper tests should cover success, `errno`, and edge argument cases; time tests should cover UTC/local conversions, leap-year boundaries, timezone changes, and syscall fallbacks where applicable.
