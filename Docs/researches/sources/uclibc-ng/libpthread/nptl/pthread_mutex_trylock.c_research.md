# Research: sources/uclibc-ng/libpthread/nptl/pthread_mutex_trylock.c

## Purpose
Implements nonblocking mutex acquisition across normal, recursive, error-checking, adaptive, robust, PI, and PP mutex variants.

## Important APIs/Data Structures
Exports `__pthread_mutex_trylock` and aliases `pthread_mutex_trylock`. Uses futex owner/death bits, robust-list enqueue macros, recursion counters, and priority ceiling fields.

## Control Flow
The function switches on internal mutex type. Simple types attempt `lll_trylock`; recursive self-lock increments counts; robust paths inspect owner-death and not-recoverable states; PI paths attempt atomic acquisition or `FUTEX_TRYLOCK_PI`; PP paths temporarily raise priority and acquire only if the lock is immediately available. Busy cases return `EBUSY` without blocking.

## Dependencies
Depends on `pthreadP.h`, atomics, low-level locks, PI futex syscalls, robust-list macros, and TPP priority helpers.

## Integration Points
Shares state transitions with lock/timedlock/unlock and exposes POSIX nonblocking semantics for applications and runtime libraries.

## Risks
Trylock must not block but still must perform full robust and priority bookkeeping when acquisition succeeds. Edge cases include owner-death races, self-lock behavior by kind, and priority rollback after failed PP acquisition.

## Test/Build Signals
Tests should assert immediate `EBUSY`, recursive success, error-check self-lock `EDEADLK`, robust `EOWNERDEAD` and `ENOTRECOVERABLE`, PI trylock error mapping, and PP priority restoration.
