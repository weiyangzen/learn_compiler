# Research: sources/uclibc-ng/libpthread/linuxthreads/queue.h

## Purpose
Defines small inline wait-queue helpers used by mutexes, semaphores, rwlocks, and cancellation extrication.

## Important APIs/Data Structures
The queue is a `pthread_descr singly linked list through each thread's p_nextwaiting field. Helpers are enqueue`, `dequeue`, `remove_from_queue`, `and queue_is_empty`.

## Control Flow
`enqueue` inserts the thread before the first lower-priority waiter, preserving descending priority and FIFO among equal priority by appending after existing equal-priority entries. `dequeue` removes the head. `remove_from_queue` searches for an exact descriptor and unlinks it. `queue_is_empty` tests the head pointer.

## Dependencies
Requires `pthread_descr` and descriptor field `p_nextwaiting` from `internals.h`/`pthread.h`; callers must supply synchronization.

## Integration Points
`semaphore.c queues sem waiters`, `rwlock.c` queues read/write waiters, and cancellation paths remove waiters before restarting them.

## Risks
The helpers are not thread-safe by themselves. Callers must hold the corresponding object lock. Reusing `p_nextwaiting` for multiple simultaneous queues would corrupt wait state.

## Test/Build Signals
Stress primitives using priority scheduling, cancellation while queued, and repeated dequeue/remove paths. Static builds should see these as inline-only helpers with no exported symbols.
