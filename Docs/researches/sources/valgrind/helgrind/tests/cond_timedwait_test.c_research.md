# Research: sources/valgrind/helgrind/tests/cond_timedwait_test.c

## Purpose
This positive timed-wait test validates that `pthread_cond_timedwait` with an already-expired absolute time returns `ETIMEDOUT` and that Helgrind tracks the lock/unlock lifecycle around it correctly.

## Important APIs/Data Structures
It uses default-initialized `pthread_mutex_t`, `pthread_cond_t`, and a zeroed `struct timespec now`. APIs include `pthread_mutex_lock`, `pthread_cond_timedwait`, `pthread_mutex_unlock`, `pthread_mutex_destroy`, and `pthread_cond_destroy`.

## Control Flow
`main()` zeros the timespec, locks the mutex, calls timed wait and asserts `ETIMEDOUT`, unlocks, then destroys both synchronization objects.

## Dependencies
The test depends on pthreads, `string.h` for `memset`, assertions, and errno constants.

## Integration Points
It serves as a clean timed-wait baseline alongside `cond_timedwait_invalid.c`.

## Risks
If a platform treats zero absolute time differently, the assertion can fail. The test relies on no other thread signaling the condition.

## Test/Build Signals
Expected behavior is normal exit and no Helgrind complaints about the timed wait or object destruction.
