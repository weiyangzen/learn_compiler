# Research: sources/valgrind/helgrind/tests/locked_vs_unlocked2.c

## Purpose
This test exercises race reporting when the earlier access held locks, one of which is destroyed before the later conflicting access. It ensures Helgrind can still describe or gracefully handle deleted locks in history.

## Important APIs/Data Structures
Mutexes `mx1a`, `mx1b`, `mx2a`, and `mx2b` protect two separate writes to global `x`. `child_fn1()` destroys `mx1a` after its access.

## Control Flow
`main()` initializes all four mutexes, starts both children, joins them, and destroys remaining locks. `child_fn1()` writes `x` while holding `mx1a/mx1b`, then destroys `mx1a`. `child_fn2()` later writes `x` while holding `mx2a/mx2b`.

## Dependencies
It depends on pthread mutex APIs, assertions, and sleep.

## Integration Points
It validates Helgrind's error-reporting lockset history when lock metadata has been deleted before a race is emitted.

## Risks
Destroying a lock before diagnostic reporting is the core edge case. Any change that avoids the destroy removes the coverage.

## Test/Build Signals
Expected stderr reports the race on `x` without crashing or losing all useful lock-context information.
