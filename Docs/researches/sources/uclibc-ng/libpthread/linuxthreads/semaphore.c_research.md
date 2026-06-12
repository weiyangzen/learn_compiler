# Research: sources/uclibc-ng/libpthread/linuxthreads/semaphore.c

## Purpose
Implements unnamed POSIX semaphores for LinuxThreads, including wait, timed wait, trywait, post, getvalue, destroy, and stubs for named semaphores.

## Important APIs/Data Structures
Operates on `sem_t fields __sem_lock`, `__sem_value`, `and __sem_waiting. Uses pthread_extricate_if` to support cancellation removal from wait queues.

## Control Flow
`sem_init` validates value and rejects process-shared semaphores. `sem_wait` decrements immediately if possible, otherwise queues the thread, installs an extrication hook, suspends until post/cancel, and exits on cancellation only if the semaphore was not acquired. `sem_post` wakes one waiter or increments the count; from a signal handler it delegates through manager `REQ_POST`. Timed wait resolves timeout races by removing itself from the queue and consuming outstanding restarts when necessary.

## Dependencies
Depends on `pthread.h`, `local semaphore.h`, `internals.h`, `spinlock.h`, `restart.h`, `queue.h`, and the manager request pipe.

## Integration Points
Manager handles signal-handler posts, cancellation invokes `new_sem_extricate_func`, and restart signals wake waiters.

## Risks
Timeout, cancellation, and signal-handler paths are race-sensitive. `sem_getvalue` is unsynchronized. Named semaphores return `ENOSYS`, so callers expecting them need feature tests.

## Test/Build Signals
Test basic wait/post, waiter FIFO by priority, cancellation during wait, timed wait timeout/success races, overflow `ERANGE`, pshared `ENOSYS`, and named semaphore stubs.
