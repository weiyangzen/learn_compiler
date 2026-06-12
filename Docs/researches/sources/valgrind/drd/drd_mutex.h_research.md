# Research: sources/valgrind/drd/drd_mutex.h

## Purpose
`drd_mutex.h` declares the mutex/spinlock state-machine API used by client-request handlers and synchronization intercepts.

## Important APIs/Data Structures
The header forward-declares `struct mutex_info` and exposes lifecycle, lock/unlock, type-name, ownership, recursion, tracing, threshold, and statistic APIs. `MutexT` comes from `drd_clientreq.h`, and `DrdThreadId` comes from `drd_thread.h`.

## Control Flow
Callers follow a pre/post pattern: initialize with `mutex_init`, call `mutex_pre_lock` before a blocking or try lock, call `mutex_post_lock` after the real operation, and call `mutex_unlock` before the real unlock releases the client mutex. Destruction uses `mutex_post_destroy`.

## Dependencies
The declarations rely on Valgrind `Addr`, DRD mutex-type enums, and thread IDs. The implementation expects client object storage and error reporting to be available.

## Integration Points
`drd_pthread_intercepts.c`, `drd_qtcore_intercepts.c`, condition-variable code, and spinlock intercepts use this API to model synchronization. Statistic getters contribute to final DRD summaries.

## Risks
The API assumes callers observe the documented ordering: post-lock must happen after the real lock succeeds, while unlock modeling happens before the real unlock. Reversing that order can create races inside DRD's model.

## Test/Build Signals
Compilation should catch mismatches in `MutexT` and `DrdThreadId`. Behavioral tests should verify the pre/post ordering around pthread, spinlock, Qt mutex, and condition-wait wrappers.
