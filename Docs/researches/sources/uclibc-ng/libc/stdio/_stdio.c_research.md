# Research: sources/uclibc-ng/libc/stdio/_stdio.c

## Purpose
Defines global stdio streams, open-file list state, initialization/termination routines, and debug validation for `FILE` invariants.

## Important APIs/Data Structures
Exports `stdin`, `stdout`, `stderr`, `optional __stdin/__stdout`, `_stdio_openlist`, `thread-lock globals`, `_stdio_init`, `_stdio_term`, `and _stdio_validate_FILE` in debug builds.

## Control Flow
Static initializers create the three standard streams; init adjusts line buffering for ttys; termination flushes writing streams and closes custom streams; validation asserts legal mode/buffer/orientation combinations.

## Dependencies
Depends on `_stdio.h`, system `isatty`, atexit behavior outside uClibc, and thread mutex support when enabled.

## Integration Points
Central runtime state for all stdio functions; fclose, fflush, fopencookie, and thread startup all interact with the open list and locks.

## Risks
Risks include open-list corruption under threads, stale locks during process termination, and invalid assumptions about `FILE` mode flag combinations.

## Test/Build Signals
Test/build signals include startup stream availability, tty buffering behavior, flushing at exit, custom stream cleanup, and debug assertion coverage.
