# Research: sources/uclibc-ng/libpthread/nptl/pthread_setname.c

## Purpose
Implements Linux `pthread_setname_np` for writing a thread's kernel task name.

## Important APIs/Data Structures
Exports `pthread_setname_np(pthread_t, const char *)`, uses `TASK_COMM_LEN` 16, `prctl(PR_SET_NAME)` for self, and `/proc/self/task/<tid>/comm` for other threads. It reads the target `struct pthread.tid` from the pthread handle.

## Control Flow
It measures the requested name, rejects names of 16 bytes or more with `ERANGE`, uses `prctl` for the current thread, otherwise formats the target task comm path, opens it with non-canceling read/write access, writes the name, maps short writes to `EIO`, and closes without cancellation side effects.

## Dependencies
Depends on `pthreadP.h`, `not-cancel.h`, procfs, `prctl`, string/fd I/O, and the target descriptor TID. The non-cancel wrappers avoid making name updates into pthread cancellation points.

## Integration Points
Pairs with `pthread_getname_np` and integrates pthread IDs with Linux task metadata exposed through `prctl` and `/proc/self/task`.

## Risks
Target thread exit, procfs restrictions, and name length semantics are the main issues. The API intentionally uses non-canceling I/O to avoid cancellation while mutating task metadata.

## Test/Build Signals
Tests should set/get self and another thread, reject too-long names, handle missing target TIDs, and verify no cancellation points are introduced.
