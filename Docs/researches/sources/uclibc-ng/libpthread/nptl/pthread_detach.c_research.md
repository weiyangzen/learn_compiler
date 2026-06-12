# Research: sources/uclibc-ng/libpthread/nptl/pthread_detach.c

## Purpose
Marks a thread as detached and frees its TCB if it has already exited.

## Important APIs/Data Structures
Exports `pthread_detach`; uses `struct pthread.joinid`, `cancelhandling`, `IS_DETACHED`, and `__free_tcb`.

## Control Flow
It validates the descriptor, atomically changes `joinid` from `NULL` to self-reference, reports `EINVAL` if already detached, and if the thread became exiting concurrently it calls `__free_tcb` to reclaim resources once.

## Dependencies
Depends on `pthreadP.h`, atomics, lifecycle cleanup, and cancelhandling exit bits.

## Integration Points
Coordinates with thread creation's initial detached state, join/timedjoin/tryjoin waiter protocol, and exit-time detached cleanup.

## Risks
Detach races with joiners and target exit are subtle; the TCB must not be freed twice or while a legal joiner owns `joinid`.

## Test/Build Signals
Tests should cover detaching live threads, detaching already-exited joinable threads, double detach `EINVAL`, invalid descriptors, and races with join.
