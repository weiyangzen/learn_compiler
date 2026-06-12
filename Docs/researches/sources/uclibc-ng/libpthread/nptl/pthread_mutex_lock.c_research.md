# Research: sources/uclibc-ng/libpthread/nptl/pthread_mutex_lock.c

## Purpose
Implements `pthread_mutex_lock` and internal lock variants for normal, recursive, error-checking, adaptive, robust, priority-inheritance, and priority-protect mutexes.

## Important APIs/Data Structures
Exports `__pthread_mutex_lock`, aliases `pthread_mutex_lock` and `__pthread_mutex_lock_internal`, and conditionally defines `__pthread_mutex_cond_lock_adjust`. It manipulates `pthread_mutex_t.__data` fields `__lock`, `__owner`, `__count`, `__nusers`, `__spins`, and robust-list links.

## Control Flow
The fast path handles normal, recursive, adaptive, and error-checking mutexes with low-level locks, owner checks, recursion count changes, and adaptive spin heuristics. The full path handles robust owner-death recovery, `EOWNERDEAD` and `ENOTRECOVERABLE`, robust list enqueueing, PI futex lock syscalls, unrecoverable PI unlock rollback, and PP ceiling checks plus thread priority-protection changes.

## Dependencies
Depends on `pthreadP.h` mutex encodings, robust-list macros, atomics, low-level futex locks, non-cancel pause helpers, and thread TID access through TLS.

## Integration Points
Pairs with `pthread_mutex_unlock.c`, `pthread_mutex_trylock.c`, `pthread_mutex_timedlock.c`, mutex initialization/attribute files, condvar wait internals, and robust-list setup from initialization/thread start.

## Risks
This is a core concurrency state machine. Bugs can cause deadlocks, owner corruption, missed robust recovery, priority leaks, or ABI-visible wrong errno values. The robust `list_op_pending` windows and PI futex syscall error handling are especially sensitive.

## Test/Build Signals
Runtime signals require stress tests for every mutex type, recursive overflow, self-lock errors, adaptive lock contention, owner death recovery, `pthread_mutex_consistent`, PI futex availability, PP ceiling enforcement, and condvar relock behavior.
