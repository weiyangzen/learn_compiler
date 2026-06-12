# Research: sources/valgrind/helgrind/tests/tc13_laog1.c

## Purpose
This is the minimal lock-order acquisition graph test. It creates a two-lock order and then reverses it to trigger a possible deadlock warning.

## Important APIs/Data Structures
Local mutexes `mx1` and `mx2` form the lock-order pair. The program uses standard mutex init/lock/unlock/destroy calls.

## Control Flow
`main()` establishes order `mx1 -> mx2`, unlocks both, then attempts `mx2 -> mx1`, which is marked as the expected error path.

## Dependencies
It depends on pthread mutexes and assertions.

## Integration Points
This file is the smallest LAOG diagnostic baseline in the suite.

## Risks
Unlock order is not central to the test; changing acquisition order removes the intended cycle.

## Test/Build Signals
Expected stderr reports a lock-order violation on the second acquisition sequence.
