# Research: sources/uclibc-ng/libpthread/nptl/pthread_timedjoin.c

## Purpose
Implements GNU `pthread_timedjoin_np`, a timed join variant that waits for thread termination until an absolute deadline.

## Important APIs/Data Structures
Exports `pthread_timedjoin_np`; uses a cleanup handler for `pd->joinid`, `lll_timedwait_tid`, target `result`, and `__free_tcb`.

## Control Flow
It validates descriptor and joinable state, rejects self/cyclic joins, atomically claims `joinid`, pushes cleanup, switches to async cancellation, waits for target TID with timeout, restores cancellation, and either returns the result/freeing the TCB on success or clears `joinid` after timeout/error.

## Dependencies
Depends on `pthreadP.h`, atomics, cancellation helpers, low-level timed TID waits, and lifecycle free code.

## Integration Points
Shares the join arbitration protocol with blocking and try joins, and consumes the thread-exit TID clear performed by clone exit.

## Risks
Timeout and cancellation paths must not leave `joinid` claimed. Unlike blocking join, failing to mark `tid = -1` on success may rely on lower-level TID state and should be covered by tests.

## Test/Build Signals
Tests should cover success before timeout, timeout with later join still possible, canceled joiner cleanup, detached target, self join, and invalid descriptor handling.
