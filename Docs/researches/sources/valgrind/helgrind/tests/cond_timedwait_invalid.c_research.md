# Research: sources/valgrind/helgrind/tests/cond_timedwait_invalid.c

## Purpose
This test checks how Helgrind and libc handle `pthread_cond_timedwait` when given an invalid absolute time with `tv_nsec >= 1000000000`.

## Important APIs/Data Structures
It uses a stack `struct timespec abstime`, statically initialized `pthread_mutex_t mutex`, and statically initialized `pthread_cond_t cond`. APIs are `time`, `pthread_mutex_lock`, `pthread_cond_timedwait`, and `pthread_mutex_unlock`.

## Control Flow
`main()` sets `abstime` two seconds in the future, deliberately overflows `tv_nsec`, locks the mutex, asserts that timed wait returns `EINVAL`, then unlocks.

## Dependencies
The test depends on pthreads, time APIs, assertions, and errno constants.

## Integration Points
It verifies Helgrind's condition timed-wait wrapper preserves invalid-argument behavior and reports expected synchronization diagnostics.

## Risks
Some libc implementations may validate timespecs differently, so expected output can be platform-sensitive. The mutex must be locked before the call to avoid mixing invalid-time behavior with bogus-condwait behavior.

## Test/Build Signals
Passing means `pthread_cond_timedwait` returns `EINVAL` and the process reaches normal exit under Helgrind.
