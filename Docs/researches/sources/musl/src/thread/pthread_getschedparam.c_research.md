# Research: sources/musl/src/thread/pthread_getschedparam.c

## Purpose
This source file implements a small libc source unit in the listed subset.

## Important APIs/data structures
Functions defined here: `pthread_getschedparam`; struct types referenced: `sched_param`; kernel syscalls used: `sched_getparam`, `sched_getscheduler`; notable state fields touched include `h`, `killlock`, `tid`.

## Control flow
the main path validates libc-level arguments, issues `syscall`/`__syscall`/`syscall_cp`, then maps negative kernel results through musl errno handling.

## Dependencies
headers: `pthread_impl.h`, `lock.h`; internal/public callees referenced: `pthread_getschedparam`, `__block_app_sigs`, `__syscall`, `__restore_sigs`; Linux syscall ABI for `sched_getparam`, `sched_getscheduler`.

## Integration points
integrates with musl pthread/C11 thread headers and the internal pthread descriptor layout; bridges those thread abstractions to Linux kernel synchronization, signal, clone, or timer syscalls.

## Risks
syscall numbers, argument order, and errno conversion must match the target ABI; concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; runtime signal: syscall wrapper tests should cover success, `errno`, and edge argument cases; thread tests should exercise uncontended, contended, timed, cancellation, and process-shared variants where applicable.
