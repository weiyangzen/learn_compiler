# Research: sources/valgrind/helgrind/tests/tc03_re_excl.c

## Purpose
This test verifies that data read by both parent and child can return to exclusive parent ownership after the child joins, allowing a later parent write without a race.

## Important APIs/Data Structures
The test allocates a `volatile int` array and uses element `x[5]`. `use()` prevents reads from being optimized away.

## Control Flow
`main()` initializes `x[5]`, creates a worker that reads it, reads it concurrently in the parent, joins the worker, then writes `x[5]` after the join.

## Dependencies
It depends on pthreads, malloc, and inline assembly in `use()`.

## Integration Points
It exercises Helgrind's read-shared to exclusive-state transition after thread join.

## Risks
The allocation is not freed, but that is not relevant to the race test. The `volatile` pointer and `use()` are important to keep accesses visible.

## Test/Build Signals
Expected output is no race report for the post-join write.
