# Research: sources/uclibc-ng/libpthread/nptl/pthread_join.c

## Purpose
Implements blocking join of a joinable thread and final reclamation of its TCB/stack after the target exits.

## Important APIs/Data Structures
Exports `pthread_join`; uses a local cleanup handler to reset `pd->joinid` if the joiner is canceled. Key fields are `struct pthread.tid`, `joinid`, `result`, and `cancelhandling`.

## Control Flow
It validates the descriptor, rejects detached targets, installs cleanup, switches to asynchronous cancellation, detects likely self/cyclic deadlock, atomically claims the single join waiter slot, waits on the target TID futex with `lll_wait_tid`, restores cancellation type, stores the target result, marks `tid = -1`, and frees the target TCB.

## Dependencies
Depends on `pthreadP.h`, atomics, low-level TID waiting, cancellation helpers, and `__free_tcb` from thread lifecycle code.

## Integration Points
Coordinates with `pthread_create.c` thread exit, `pthread_detach.c`, `pthread_tryjoin.c`, and `pthread_timedjoin.c` through the shared `joinid` and `tid` protocol.

## Risks
Only one waiter is allowed; races with detach or timeout/cancellation must restore `joinid`. TCB reclamation after join is lifetime-critical.

## Test/Build Signals
Tests should cover normal join result, self-join `EDEADLK`, detached target `EINVAL`, double join/waiter races, cancellation of a joiner, and joining an already-exited thread.
