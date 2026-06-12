# Research: sources/musl/src/unistd/mipsn32/lseek.c

## Purpose
This source file implements POSIX unistd API behavior as thin syscall wrappers or small libc helpers. In this file the primary exported implementation is `__lseek`.

## Important APIs/data structures
Functions defined here: `__lseek`; weak/compat aliases: `__lseek -> lseek`; kernel syscalls used: `lseek`; notable state fields touched include `h`.

## Control flow
the main path validates libc-level arguments, issues `syscall`/`__syscall`/`syscall_cp`, then maps negative kernel results through musl errno handling; lock-free sections rely on atomic operations and retry loops around shared integer state.

## Dependencies
headers: `unistd.h`, `syscall.h`; internal/public callees referenced: `__lseek`, `__asm__`, `__volatile__`, `__syscall_ret`; Linux syscall ABI for `lseek`.

## Integration points
integrates with `<unistd.h>`/POSIX process and file-descriptor APIs; acts as libc boundary glue over Linux kernel syscalls; weak aliases preserve ABI names and compatibility entry points.

## Risks
syscall numbers, argument order, and errno conversion must match the target ABI; time range, integer overflow, and 32-bit versus 64-bit ABI differences are easy regression points; concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; runtime signal: syscall wrapper tests should cover success, `errno`, and edge argument cases; unistd tests should cover descriptor/path validity, permission errors, cancellation points, and architecture-specific return conventions.
