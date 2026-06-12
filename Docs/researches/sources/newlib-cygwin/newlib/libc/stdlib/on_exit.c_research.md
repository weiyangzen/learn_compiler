# Research: sources/newlib-cygwin/newlib/libc/stdlib/on_exit.c

## Purpose
Provides the glibc-style `on_exit` registration API, allowing exit handlers that receive both the process status and a user argument.

## Important APIs/Data Structures
Exports `on_exit(void (*)(int, void *), void *)`. It registers via `__register_exitproc` using the `__et_onexit` handler type from `atexit.h`.

## Control Flow
The function casts the two-argument callback to the generic exit-proc callback type and forwards the callback, argument, and a null DSO handle to `__register_exitproc`.

## Dependencies
Depends on `<stdlib.h>`, `atexit.h`, and, under `_REENT_SMALL`, `on_exit_args.h`.

## Integration Points
Integrates with the common `atexit`/`__cxa_atexit` LIFO exit-handler list. Under `_REENT_SMALL`, it references `__on_exit_args` so the static argument store is linked when this API is used.

## Risks
The callback cast relies on `__register_exitproc` dispatching by handler type. Failures propagate from allocator-backed exit table growth.

## Test/Build Signals
Tests should register mixed `atexit` and `on_exit` handlers and verify reverse registration order plus status/argument delivery. `_REENT_SMALL` builds should verify the first static slots do not require malloc.
