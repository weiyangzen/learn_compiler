# Research: sources/valgrind/helgrind/tests/tc09_bad_unlock.c

## Purpose
This negative test verifies Helgrind reports several invalid `pthread_mutex_unlock` cases.

## Important APIs/Data Structures
`nearly_main()` uses mutexes `mx1` and `mx2`, a bogus integer buffer cast as a mutex, and a child that tries to unlock a mutex held by the parent.

## Control Flow
`nearly_main()` unlocks an already-unlocked mutex, starts a child to unlock a parent-held mutex, optionally unlocks a bogus memory address, then returns with `mx2` still locked to trigger stack-frame locked-lock reporting. `main()` runs `nearly_main()` twice.

## Dependencies
It depends on pthreads and Valgrind OS macros from `config.h`.

## Integration Points
The test exercises mutex misuse diagnostics, including platform-specific skips for FreeBSD. `Makefile.am` suppresses an unused-variable warning.

## Risks
Bogus unlock behavior is libc-dependent and can crash on some platforms, hence conditional exclusion.

## Test/Build Signals
Expected stderr reports bad unlocks and locked-lock-at-frame-exit diagnostics.
