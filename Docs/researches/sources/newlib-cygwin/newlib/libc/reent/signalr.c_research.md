# Research: sources/newlib-cygwin/newlib/libc/reent/signalr.c

## Purpose
Implements reentrant syscall wrappers needed by signal handling.

## Important APIs/Data Structures
`_kill_r`, `_getpid_r`, and dummy symbol when `REENTRANT_SYSCALLS_PROVIDED` is defined.

## Control Flow
`_kill_r` clears global `errno`, calls `_kill`, and copies failures into the supplied `_reent`; `_getpid_r` simply calls `_getpid` because it is not expected to set errno.

## Dependencies
`reent.h`, `signal.h`, `unistd.h`, `_syslist.h`, and target `_kill`/`_getpid`.

## Integration Points
Used by `signal.c` and `raise.c` to implement default signal delivery through the target system layer.

## Risks
If the target `kill` does not set global errno on failure, reentrant errno is not updated. `_getpid_r` ignores its reent argument by design.

## Test/Build Signals
Tests should cover kill failure errno propagation, successful signal delivery path, and target-provided wrapper suppression.
