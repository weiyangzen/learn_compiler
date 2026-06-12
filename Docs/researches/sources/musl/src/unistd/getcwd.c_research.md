# Research: sources/musl/src/unistd/getcwd.c

## Purpose
This source file implements `getcwd` with kernel syscall handling and error translation.

## Important APIs/data structures
kernel syscalls used: `getcwd`; notable state fields touched include `h`.

## Control flow
the file is mostly a straight-through wrapper: validate inputs, delegate to the internal helper or syscall, and return the musl/POSIX result.

## Dependencies
headers: `unistd.h`, `errno.h`, `limits.h`, `string.h`, `syscall.h`; Linux syscall ABI for `getcwd`.

## Integration points
integrates with `<unistd.h>`/POSIX process and file-descriptor APIs; acts as libc boundary glue over Linux kernel syscalls.

## Risks
syscall numbers, argument order, and errno conversion must match the target ABI.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; runtime signal: syscall wrapper tests should cover success, `errno`, and edge argument cases; unistd tests should cover descriptor/path validity, permission errors, cancellation points, and architecture-specific return conventions.
