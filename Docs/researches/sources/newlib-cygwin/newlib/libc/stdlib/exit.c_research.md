# Research: sources/newlib-cygwin/newlib/libc/stdlib/exit.c

## Purpose
`exit.c` implements normal process termination with registered exit callbacks and stdio cleanup before calling `_exit`.

## Important APIs/Data Structures
`exit(int code)` is exported. It calls `__call_exitprocs(code, NULL)`, optional `__stdio_exit_handler`, and `_exit(code)`.

## Control Flow
In lite-exit builds it weakly checks whether `__call_exitprocs` was linked before calling it. Then it invokes the stdio exit handler if non-null and finally terminates through `_exit`.

## Dependencies
It depends on `stdlib.h`, `unistd.h`, `reent.h`, `atexit.h`, `__call_exitprocs`, `__stdio_exit_handler`, `_exit`, and optional `_LITE_EXIT` weak-reference behavior.

## Integration Points
This is the normal termination path that consumes registrations from `atexit`, `on_exit`, and `__cxa_atexit`, then lets stdio flush/close streams.

## Risks
If an exit callback does not return or calls `exit` recursively, behavior depends on `__call_exitprocs` safeguards. Lite-exit can omit callback machinery. `_exit` must not return.

## Test/Build Signals
Tests should verify atexit LIFO order, stdio flushing through `__stdio_exit_handler`, exit status propagation to `_exit`, and lite-exit builds without linked callback machinery.
