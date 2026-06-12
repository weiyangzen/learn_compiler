# Research: sources/uclibc-ng/libpthread/nptl/pthread_mutex_unlock.c

## Purpose
Implements mutex unlock for all uClibc-ng NPTL mutex variants, including user-count-sensitive internal unlocks used by condition variables.

## Important APIs/Data Structures
Exports `__pthread_mutex_unlock_usercnt`, `__pthread_mutex_unlock`, and aliases `pthread_mutex_unlock` and `__pthread_mutex_unlock_internal`. Uses the same mutex `__data` ownership, count, kind, futex, robust-list, and priority-ceiling fields as lock code.

## Control Flow
Fast paths reset owner and release low-level locks for normal/adaptive mutexes, decrement recursion for recursive mutexes, and check ownership for error-checking mutexes. Full paths validate robust and PI ownership, mark inconsistent robust mutexes unrecoverable when needed, dequeue robust-list entries, release PI futexes with `FUTEX_UNLOCK_PI`, restore priority-protect state, wake futex waiters, and adjust `__nusers` when requested.

## Dependencies
Depends on mutex encodings from `pthreadP.h`, robust-list macros, atomics, low-level lock/futex helpers, and TPP priority helpers.

## Integration Points
Complements lock/trylock/timedlock and is used by public callers plus internal condvar paths. Robust consistency APIs and initialization determine how unlock interprets owner state.

## Risks
Unlocking the wrong owner, mishandling recursive counts, failing to clear robust `list_op_pending`, or not restoring PP priority can create deadlocks or priority leaks. Wrong `__nusers` handling affects destroy safety.

## Test/Build Signals
Tests should cover EPERM cases, recursive decrement behavior, robust inconsistent unlock to not-recoverable, PI futex handoff, PP priority restoration, and condition-variable internal unlock paths.
