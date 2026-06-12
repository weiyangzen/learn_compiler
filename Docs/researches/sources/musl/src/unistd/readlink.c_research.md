# Research: sources/musl/src/unistd/readlink.c

## Purpose
This source file implements POSIX unistd API behavior as thin syscall wrappers or small libc helpers. In this file the primary exported implementation is `readlink`.

## Important APIs/data structures
Functions defined here: `readlink`; kernel syscalls used: `readlink`, `readlinkat`; notable state fields touched include `h`.

## Control flow
the main path validates libc-level arguments, issues `syscall`/`__syscall`/`syscall_cp`, then maps negative kernel results through musl errno handling.

## Dependencies
headers: `unistd.h`, `fcntl.h`, `syscall.h`; internal/public callees referenced: `__syscall`, `__syscall_ret`; Linux syscall ABI for `readlink`, `readlinkat`.

## Integration points
integrates with `<unistd.h>`/POSIX process and file-descriptor APIs; acts as libc boundary glue over Linux kernel syscalls.

## Risks
syscall numbers, argument order, and errno conversion must match the target ABI.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; runtime signal: syscall wrapper tests should cover success, `errno`, and edge argument cases; unistd tests should cover descriptor/path validity, permission errors, cancellation points, and architecture-specific return conventions.
