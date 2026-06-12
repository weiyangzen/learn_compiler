# Research: sources/newlib-cygwin/newlib/libc/stdlib/__call_atexit.c

## Purpose
`__call_atexit.c` owns the global atexit list and implements execution of registered exit and DSO-finalization callbacks.

## Important APIs/Data Structures
`__call_exitprocs(int code, void *d)` is the main API. The file defines `struct _atexit *__atexit`, `__atexit_recursive_mutex`, optional constructor `register_fini`, and uses callback metadata from `atexit.h`.

## Control Flow
The caller acquires the recursive lock, walks `_atexit` blocks from newest to oldest, scans each block in reverse registration order, skips callbacks for other DSOs, removes a callback before invoking it, unlocks while running user code, calls the correct signature based on metadata, relocks, restarts if callbacks registered more callbacks or the list changed, and frees empty dynamic blocks when enabled.

## Dependencies
It depends on `stdlib.h`, `reent.h`, `sys/lock.h`, `atexit.h`, weak `free`, optional `_WANT_REGISTER_FINI`, `_HAVE_INITFINI_ARRAY`, `_ATEXIT_DYNAMIC_ALLOC`, `_REENT_SMALL`, and thread-lock support.

## Integration Points
The function is called by `exit.c` and `cxa_finalize.c`; it consumes registrations made by `atexit.c`, `cxa_atexit.c`, and on-exit code. Optional `register_fini` integrates libc finalizers into the same LIFO list.

## Risks
User callbacks can call `exit` or register more callbacks, so restart logic and pre-call removal are critical. Unlocking during callbacks prevents deadlocks but allows list mutation. Dynamic block freeing depends on weak `free` availability.

## Test/Build Signals
Tests should cover LIFO ordering, recursive registration during exit, DSO-filtered finalization, plain/on_exit/CXA signatures, dynamic block cleanup, and no deadlock when callbacks register more handlers.
