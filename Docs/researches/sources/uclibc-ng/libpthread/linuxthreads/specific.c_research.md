# Research: sources/uclibc-ng/libpthread/linuxthreads/specific.c

## Purpose
Implements POSIX thread-specific data keys, per-thread value storage, key deletion cleanup, and destructor iteration at thread exit.

## Important APIs/Data Structures
Uses global `pthread_keys[PTHREAD_KEYS_MAX]`, `pthread_keys_mutex`, `and two-level per-thread p_specific arrays sized by PTHREAD_KEY_1STLEVEL_SIZE and PTHREAD_KEY_2NDLEVEL_SIZE. Public APIs are pthread_key_create`, `pthread_key_delete`, `pthread_setspecific`, `and pthread_getspecific; exit cleanup is __pthread_destroy_specifics`.

## Control Flow
Key creation scans for a free slot under the mutex. Deletion clears the key and, if threads exist, walks the live list to null the value in each active thread. `pthread_setspecific` lazily allocates the second-level array for the calling thread. Destruction loops up to `PTHREAD_DESTRUCTOR_ITERATIONS`, clearing values before invoking destructors, then frees all per-thread arrays.

## Dependencies
Depends on `pthread.h`, `internals.h`, `spinlock.h`, `restart.h`, malloc/calloc/free, and live-thread list state.

## Integration Points
`join.c` invokes `__pthread_destroy_specifics` during thread exit. `manager.c` frees descriptors after this cleanup.

## Risks
`pthread_setspecific` checks key state without holding `pthread_keys_mutex`, so deletion races rely on existing LinuxThreads assumptions. Destructors can recreate values, requiring iteration limits.

## Test/Build Signals
Test key exhaustion, delete invalid/in-use keys, lazy allocation failure, destructor iteration/recreation, cross-thread key deletion, and thread exit cleanup.
