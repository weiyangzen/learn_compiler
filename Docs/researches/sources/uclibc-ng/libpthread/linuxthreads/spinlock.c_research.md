# Research: sources/uclibc-ng/libpthread/linuxthreads/spinlock.c

## Purpose
Implements LinuxThreads internal fastlocks, alternate timed fastlocks, CAS emulation, and primitive spin acquisition.

## Important APIs/Data Structures
Exports `__pthread_lock`, `__pthread_unlock`, `__pthread_alt_lock`, `__pthread_alt_timedlock`, `__pthread_alt_unlock`, `optional __pthread_has_cas`, `and __pthread_compare_and_swap. Fastlock status encodes lock ownership and waiter lists; alternate locks use struct wait_node` with an abandoned flag.

## Control Flow
Normal fastlocks try CAS from free to held, otherwise link the current thread through `p_nextlock` and suspend. Unlock selects the highest-priority waiter, removes it, clears its wait link, and restarts it. Alternate locks queue wait nodes so timed waiters can abandon nodes safely; unlock cleans abandoned nodes and wakes the highest-priority active waiter. CAS fallback serializes updates through a spinlock. Raw spin acquisition yields, then sleeps with `nanosleep`.

## Dependencies
Depends on architecture `pt-machine.h primitives through spinlock.h`, `restart.h`, scheduler APIs, memory barriers, and descriptor fields.

## Integration Points
All higher-level primitives rely on this file: mutexes, semaphores, rwlocks, joins, TSD, and manager handles.

## Risks
Bit-encoded pointers, memory ordering, spurious wakeups, abandoned timed wait nodes, and CAS fallback paths are all fragile. A mistake here becomes a global deadlock or lost wakeup.

## Test/Build Signals
Run lock contention, priority waiter selection, timedlock timeout races, cancellation-adjacent spurious wakeups, CAS/no-CAS builds, and SMP stress tests.
