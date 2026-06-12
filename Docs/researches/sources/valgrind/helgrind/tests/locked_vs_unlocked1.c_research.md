# Research: sources/valgrind/helgrind/tests/locked_vs_unlocked1.c

## Purpose
This test checks Helgrind's ability to show held-lock context for a race where one access is protected and the other is not.

## Important APIs/Data Structures
Global mutex `mx` optionally protects writes to global `x`. `child_fn()` locks only if its argument is non-null.

## Control Flow
`main()` starts two children with opposite lock behavior. A command-line argument reverses which access occurs first. Sleeps make the race history repeatable.

## Dependencies
It depends on pthreads, sleep, stdio, and process arguments.

## Integration Points
The Makefile distributes forward and reverse `.vgtest` variants to test both history and primary error lockset retention.

## Risks
The test depends on sleep ordering to control which access Helgrind treats as earlier. Argument-driven reversal must stay aligned with expected files.

## Test/Build Signals
Expected stderr reports a race on `x` and shows one access with `mx` held and the other with no lock held.
