# Research: sources/musl/src/unistd/faccessat.c

## Purpose
This source file implements POSIX unistd API behavior as thin syscall wrappers or small libc helpers. In this file the primary exported implementation is `checker`.

## Important APIs/data structures
Functions defined here: `checker`, `faccessat`; struct types referenced: `ctx`; kernel syscalls used: `setregid`, `getegid`, `setreuid`, `geteuid`, `exit`, `faccessat`, `write`, `faccessat2`, `close`, `read`; notable state fields touched include `h`, `fd`, `filename`, `amode`, `p`.

## Control flow
the main path validates libc-level arguments, issues `syscall`/`__syscall`/`syscall_cp`, then maps negative kernel results through musl errno handling; thread creation paths prepare attributes, stack/TLS metadata, signal masks, and then enter the architecture clone trampoline.

## Dependencies
headers: `unistd.h`, `fcntl.h`, `sys/wait.h`, `syscall.h`, `pthread_impl.h`; internal/public callees referenced: `__syscall`, `__syscall_ret`, `__block_all_sigs`, `__clone`, `__sys_wait4`, `__restore_sigs`; Linux syscall ABI for `setregid`, `getegid`, `setreuid`, `geteuid`, `exit`, `faccessat`, `write`, `faccessat2`, `close`, `read`.

## Integration points
integrates with `<unistd.h>`/POSIX process and file-descriptor APIs; acts as libc boundary glue over Linux kernel syscalls.

## Risks
syscall numbers, argument order, and errno conversion must match the target ABI; concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; runtime signal: syscall wrapper tests should cover success, `errno`, and edge argument cases; unistd tests should cover descriptor/path validity, permission errors, cancellation points, and architecture-specific return conventions.
