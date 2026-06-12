# Research: sources/newlib-cygwin/newlib/libc/reent/execr.c

## Purpose
Implements reentrant wrappers for process execution and waiting syscalls.

## Important APIs/Data Structures
`_execve_r`, optional `_fork_r`, `_wait_r`, dummy symbol under `REENTRANT_SYSCALLS_PROVIDED` or `NO_EXEC`.

## Control Flow
Each wrapper clears global `errno`, calls the underlying system function, copies nonzero `errno` into the supplied `_reent` object on failure, and returns the raw syscall result. `_fork_r` is omitted when `NO_FORK` is defined.

## Dependencies
`reent.h`, `unistd.h`, `sys/wait.h`, `_syslist.h`, and target `_execve`, `_fork`, `_wait` implementations.

## Integration Points
Used by libc functions and callers that need per-thread/per-reent errno for process operations.

## Risks
Targets without exec support compile only a dummy. Correct behavior depends on the system layer setting global `errno` before returning `-1`.

## Test/Build Signals
Included at EL/IX level 3. Tests should cover exec failure errno propagation, fork absence via `NO_FORK`, wait errno propagation, and dummy builds under `NO_EXEC`.
