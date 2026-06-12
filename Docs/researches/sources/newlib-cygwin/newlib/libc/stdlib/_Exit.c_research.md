# Research: sources/newlib-cygwin/newlib/libc/stdlib/_Exit.c

## Purpose
`_Exit.c` implements the C99 immediate process termination API without stdio flushing or atexit cleanup.

## Important APIs/Data Structures
`_Exit(int code)` is the exported function and simply calls `_exit(code)`.

## Control Flow
Control enters `_Exit`, passes the status code directly to `_exit`, and does not return.

## Dependencies
It depends on `stdlib.h`, `unistd.h` for `_exit`, and `reent.h` for newlib environment consistency.

## Integration Points
It is the no-cleanup termination counterpart to `exit.c`, used when callers need to bypass `__call_exitprocs` and `__stdio_exit_handler`.

## Risks
Because cleanup is skipped, buffered output may be lost and temporary files or application resources may remain. Correctness depends on the target supplying `_exit`.

## Test/Build Signals
Runtime tests should verify that registered `atexit` handlers and stdio flush hooks are not run. Build signals are a defined `_Exit` symbol linked to the system `_exit` primitive.
