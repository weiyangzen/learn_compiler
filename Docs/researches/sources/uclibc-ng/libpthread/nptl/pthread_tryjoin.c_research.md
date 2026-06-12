# Research: sources/uclibc-ng/libpthread/nptl/pthread_tryjoin.c

## Purpose
Implements GNU `pthread_tryjoin_np`, a nonblocking join attempt for joinable threads.

## Important APIs/Data Structures
Exports `pthread_tryjoin_np`; uses `pd->tid`, `pd->joinid`, `pd->result`, and `__free_tcb`.

## Control Flow
It validates the descriptor when debugging is enabled, rejects detached and self/cyclic joins, returns `EBUSY` if the TID is not yet cleared, atomically claims `joinid`, copies the result, frees the TCB, and returns success.

## Dependencies
Depends on `pthreadP.h`, atomics, and thread lifecycle cleanup.

## Integration Points
Shares joinable lifecycle with `pthread_join`, `pthread_timedjoin_np`, `pthread_detach`, and thread exit in `pthread_create.c`.

## Risks
Nonblocking observation of `pd->tid` must align with clone clear-TID semantics. Races with other waiters or detach return `EINVAL`/`EBUSY` and must not double-free.

## Test/Build Signals
Tests should cover not-yet-exited `EBUSY`, successful tryjoin after exit, duplicate waiter `EINVAL`, detached target, and returned thread value.
