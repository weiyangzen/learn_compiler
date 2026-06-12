# Research: sources/uclibc-ng/libpthread/nptl/pthread_getname.c

## Purpose
Implements Linux `pthread_getname_np` for reading a thread's kernel task name.

## Important APIs/Data Structures
Exports `pthread_getname_np(pthread_t, char *, size_t)`, uses `TASK_COMM_LEN` 16, `prctl(PR_GET_NAME)` for self, and `/proc/self/task/<tid>/comm` for other threads.

## Control Flow
It rejects buffers smaller than 16 with `ERANGE`; for self it delegates to `prctl`; for other threads it opens the proc comm file with non-canceling I/O, reads up to the caller buffer, strips a trailing newline, NUL-terminates, maps full-buffer reads to `ERANGE`, and closes without cancellation side effects.

## Dependencies
Depends on `pthreadP.h`, `not-cancel.h`, procfs, `prctl`, fd I/O, and `struct pthread.tid`.

## Integration Points
Pairs with `pthread_setname_np` and Linux task naming exposed through procfs/prctl.

## Risks
Procfs may be unavailable, target TID may exit, and exact 16-byte kernel limit must be preserved. Non-canceling I/O is required to avoid creating unintended cancellation points.

## Test/Build Signals
Tests should cover self and other-thread names, small buffers, names with maximum length, exited target behavior, and procfs-less environments if supported.
