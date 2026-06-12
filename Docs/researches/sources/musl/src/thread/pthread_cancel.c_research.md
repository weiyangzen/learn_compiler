# Research: sources/musl/src/thread/pthread_cancel.c

## Purpose
This source file implements pthread cancellation request delivery and cancellation-point interaction.

## Important APIs/data structures
Functions defined here: `__cancel`, `__syscall_cp_c`, `_sigaddset`, `cancel_handler`, `__testcancel`, `init_cancellation`, `pthread_cancel`; local macros/constants: `_GNU_SOURCE`; struct types referenced: `sigaction`; kernel syscalls used: `close`, `tkill`; notable state fields touched include `h`, `canceldisable`, `cancelasync`, `cancel`, `__bits`, `uc_mcontext`, `MC_PC`, `uc_sigmask`, `MC_GOT`, `tid`.

## Control flow
the main path validates libc-level arguments, issues `syscall`/`__syscall`/`syscall_cp`, then maps negative kernel results through musl errno handling; lock-free sections rely on atomic operations and retry loops around shared integer state.

## Dependencies
headers: `string.h`, `pthread_impl.h`, `syscall.h`; internal/public callees referenced: `__cancel`, `__syscall_cp_asm`, `__syscall_cp_c`, `__pthread_self`, `pthread_exit`, `__syscall`, `pthread_sigmask`, `__testcancel`, `__libc_sigaction`, `pthread_cancel`, `pthread_self`, `pthread_kill`; Linux syscall ABI for `close`, `tkill`; current thread descriptor from musl TLS.

## Integration points
integrates with musl pthread/C11 thread headers and the internal pthread descriptor layout; bridges those thread abstractions to Linux kernel synchronization, signal, clone, or timer syscalls.

## Risks
syscall numbers, argument order, and errno conversion must match the target ABI; concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads; signal-mask and async-signal interactions require care.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; runtime signal: syscall wrapper tests should cover success, `errno`, and edge argument cases; thread tests should exercise uncontended, contended, timed, cancellation, and process-shared variants where applicable.
