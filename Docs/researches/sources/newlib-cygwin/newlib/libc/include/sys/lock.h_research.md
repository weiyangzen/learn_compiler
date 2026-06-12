# Research: sources/newlib-cygwin/newlib/libc/include/sys/lock.h

## Purpose
This header defines Newlib's internal lock abstraction used by stdio, reentrancy, malloc, and other libc subsystems. It supports a no-op lock model for single-threaded builds and a retargetable opaque lock model for multithreaded ports.

## Important APIs/Data Structures
In `__SINGLE_THREAD__` builds, `_LOCK_T` and `_LOCK_RECURSIVE_T` are `int` and all operations are no-ops. Otherwise `_LOCK_T` is `struct __lock *`, recursive locks alias the same type, and macros route to `__retarget_lock_*` functions for init, close, acquire, try-acquire, and release.

## Control Flow
Compile-time branching selects no-op or retargetable implementations. The non-single-thread path uses macros such as `__lock_acquire(lock)` to take the address or pass the opaque lock handle to external retarget hooks.

## Dependencies
It includes `newlib.h` and `_ansi.h`. The retargetable path depends on platform implementations of the declared `__retarget_lock_*` functions.

## Integration Points
`sys/reent.h` embeds `_flock_t` in `FILE` structures, and `sys/stdio.h` uses these macros for stream locking. Other Newlib internals use the same abstraction to avoid a hard dependency on pthreads.

## Risks
If a multithreaded target fails to provide correct retarget hooks, libc synchronization is broken. Recursive and non-recursive locks sharing one type means behavior must be implemented by the target functions, not inferred from type differences.

## Test/Build Signals
Single-thread builds should optimize lock operations away. Multithreaded tests should stress stdio locking, recursive acquisition, try-lock return values, destruction paths, and contention across threads.
