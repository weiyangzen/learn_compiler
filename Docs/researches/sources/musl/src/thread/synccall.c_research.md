# Research: sources/musl/src/thread/synccall.c

## Purpose
This source file runs synchronized callbacks across all live threads using signals and thread list coordination.

## Important APIs/data structures
Functions defined here: `dummy_0`, `dummy`, `handler`, `__synccall`; weak/compat aliases: `dummy_0 -> __tl_lock`, `dummy_0 -> __tl_unlock`; struct types referenced: `sigaction`; kernel syscalls used: `gettid`, `tkill`; notable state fields touched include `h`, `tid`, `sa_flags`, `sa_handler`, `threads_minus_1`, `sa_mask`, `next`.

## Control flow
the main path validates libc-level arguments, issues `syscall`/`__syscall`/`syscall_cp`, then maps negative kernel results through musl errno handling; loops handle retry, list traversal, parser scanning, or cleanup until the required state transition completes.

## Dependencies
headers: `pthread_impl.h`, `semaphore.h`, `string.h`; internal/public callees referenced: `__pthread_self`, `sem_post`, `sem_wait`, `__synccall`, `__block_app_sigs`, `__tl_lock`, `__block_all_sigs`, `pthread_setcancelstate`, `sem_init`, `__syscall`, `__libc_sigaction`, `sem_destroy`, `__tl_unlock`, `__restore_sigs`; Linux syscall ABI for `gettid`, `tkill`; current thread descriptor from musl TLS; global musl libc state.

## Integration points
integrates with musl pthread/C11 thread headers and the internal pthread descriptor layout; bridges those thread abstractions to Linux kernel synchronization, signal, clone, or timer syscalls; weak aliases preserve ABI names and compatibility entry points.

## Risks
syscall numbers, argument order, and errno conversion must match the target ABI; concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads; signal-mask and async-signal interactions require care.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; runtime signal: syscall wrapper tests should cover success, `errno`, and edge argument cases; thread tests should exercise uncontended, contended, timed, cancellation, and process-shared variants where applicable.
