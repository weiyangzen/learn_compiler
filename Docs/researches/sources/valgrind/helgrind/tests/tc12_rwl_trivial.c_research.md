# Research: sources/valgrind/helgrind/tests/tc12_rwl_trivial.c

## Purpose
This test performs basic reader-writer lock operations and then deliberately unlocks an unowned rwlock to check Helgrind's rwlock state tracking.

## Important APIs/Data Structures
The local `pthread_rwlock_t rwl` is write-locked, read-locked twice, unlocked accordingly, then over-unlocked. `safe-pthread.h` wraps `pthread_rwlock_unlock`.

## Control Flow
`main()` initializes the rwlock, exercises one write lock/unlock and two read locks/unlocks, calls one extra unlock, checks platform-specific return behavior, destroys the lock, and exits.

## Dependencies
It depends on `_GNU_SOURCE`, pthread rwlocks, assertions, and `safe-pthread.h`.

## Integration Points
This is a simple rwlock baseline and misuse test. Expected stderr variants account for Darwin and FreeBSD behavior.

## Risks
glibc may return success for invalid rwlock unlocks, so the test distinguishes libc return values from Helgrind diagnostics.

## Test/Build Signals
Expected output includes the invalid rwlock unlock diagnostic while balanced operations remain clean.
