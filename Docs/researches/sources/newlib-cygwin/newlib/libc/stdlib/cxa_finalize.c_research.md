# Research: sources/newlib-cygwin/newlib/libc/stdlib/cxa_finalize.c

## Purpose
`cxa_finalize.c` implements the C++ ABI finalization hook for all destructors or destructors associated with one DSO handle.

## Important APIs/Data Structures
`__cxa_finalize(void *d)` calls `__call_exitprocs(0, d)`.

## Control Flow
The function delegates directly to the shared atexit execution engine with exit code zero and the supplied DSO filter.

## Dependencies
It depends on `stdlib.h`, `reent.h`, `atexit.h`, and `__call_exitprocs`.

## Integration Points
Dynamic unload code and process termination paths can use this symbol to run `__cxa_atexit` callbacks.

## Risks
All ordering, recursion, and DSO-filtering behavior is inherited from `__call_exitprocs`. Passing `NULL` requests all callbacks, not just one DSO.

## Test/Build Signals
Tests should register multiple DSO handles via `__cxa_atexit` and verify selective and global finalization behavior.
