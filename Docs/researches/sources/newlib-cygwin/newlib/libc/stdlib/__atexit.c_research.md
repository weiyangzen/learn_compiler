# Research: sources/newlib-cygwin/newlib/libc/stdlib/__atexit.c

## Purpose
`__atexit.c` implements registration for `atexit`, `on_exit`, and `__cxa_atexit`-style callbacks, including lite-exit and small-reentrancy support.

## Important APIs/Data Structures
`__register_exitproc(int type, void (*fn)(void), void *arg, void *d)` is the central API. Data structures include global `__atexit0`, linked `struct _atexit` blocks, optional `struct _on_exit_args`, callback type bits `_fntypes`, C++ destructor bits `_is_cxa`, and DSO handles.

## Control Flow
The function acquires the recursive atexit lock, initializes `__atexit` to the static block if needed, allocates a new block when the current one is full and dynamic allocation is enabled, allocates or locates argument metadata for non-plain callbacks, records arguments/type/DSO metadata, stores the function pointer, increments the index, releases the lock, and returns status.

## Dependencies
It depends on `stddef.h`, `stdlib.h`, `reent.h`, `sys/lock.h`, `atexit.h`, weak `malloc`, `__atexit_recursive_mutex`, optional `_LITE_EXIT`, `_ATEXIT_DYNAMIC_ALLOC`, `_REENT_SMALL`, and `MALLOC_PROVIDED` configuration.

## Integration Points
It is called by `atexit.c`, `cxa_atexit.c`, and on-exit implementations. Its global list is consumed by `__call_exitprocs` in `__call_atexit.c` during normal process exit or DSO unload.

## Risks
If dynamic allocation is disabled or weak `malloc` is unavailable, registrations beyond static capacity fail. Locking must protect recursive and concurrent registrations. Lite-exit weak references intentionally change link-time pull-in behavior.

## Test/Build Signals
Tests should cover at least 32 registrations, overflow/dynamic-allocation behavior, `__cxa_atexit` metadata, DSO handles, `_REENT_SMALL` argument storage, and LIFO execution through `__call_exitprocs`.
