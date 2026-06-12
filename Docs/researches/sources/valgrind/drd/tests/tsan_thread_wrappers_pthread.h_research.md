# Research: sources/valgrind/drd/tests/tsan_thread_wrappers_pthread.h

## Purpose
Provides pthread-backed wrapper classes and annotation macros used by ThreadSanitizer-derived DRD unit tests to express mutexes, condition variables, semaphores, atomics, and thread lifecycle helpers.

## Important APIs/Data Structures
types/classes: `timeval`, `timespec`, `Closure`, `CondVar`, `SpinLock`, `Condition`, `Mutex`, `MutexLock`, `RWLock`, `ReaderLockScoped`, `WriterLockScoped`, `MyThread`; functions/methods: `ANNOTATE_BENIGN_RACE_SIZED`, `GetCurrentTimeMillis`, `timeval2timespec`, `SpinLock`, `Lock`, `Unlock`, `Condition`, `Eval`, `Mutex`, `TryLock`, `ReaderLock`, `ReaderTryLock`, `ReaderUnlock`, `LockWhen`, `ReaderLockWhen`, `Await`, `ReaderLockWhenWithTimeout`, `LockWhenWithTimeout`, `AwaitWithTimeout`, `WaitLoop`, `WaitLoopWithTimeout`, `MutexLock`, `CondVar`, `Wait`; macros/constants: `THREAD_WRAPPERS_PTHREAD_H`, `NO_BARRIER`, `NO_TLS`, `ANNOTATE_NO_OP`, `ANNOTATE_EXPECT_RACE`, `CHECK`, `NEEDS_SEPERATE_RW_LOCK`, `memalign`; state variables: `kMallocUsesMutex`, `mu_`, `Eval`, `TryLock`, `ReaderTryLock`, `ReaderLockWhenWithTimeout`, `LockWhenWithTimeout`, `AwaitWithTimeout`, `WaitLoopWithTimeout`, `retcode`, `cv_`, `signal_at_unlock_`.

## Control Flow
This header provides inline/unit-test helper code. Consuming tests instantiate the wrapper types, call their lock/wait/thread helpers, and rely on assertions plus DRD annotations to validate behavior. Prominent helpers include `ANNOTATE_BENIGN_RACE_SIZED`, `GetCurrentTimeMillis`, `timeval2timespec`, `SpinLock`, `Lock`, `Unlock`, `Condition`, `Eval`, `Mutex`, `TryLock`, `ReaderLock`, `ReaderTryLock`.

## Dependencies
includes `<pthread.h>`, `<semaphore.h>`, `<unistd.h>`, `<queue>`, `<stdio.h>`, `<limits.h>`, `<libkern/OSAtomic.h>`, `<cstdint>`, `<string>`, `<sys/time.h>`, `<time.h>`, `"../../drd/drd.h"`, `<assert.h>`; uses pthread, pthread barriers, pthread rwlocks, pthread spinlocks, DRD annotations/client requests.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target.

## Risks
C++ standard-library implementation details affect what DRD observes; client annotations must remain paired and correctly scoped or they can hide real races or create false positives.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target.
