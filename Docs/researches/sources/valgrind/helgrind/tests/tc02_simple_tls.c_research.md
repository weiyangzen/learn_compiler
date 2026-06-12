# Research: sources/valgrind/helgrind/tests/tc02_simple_tls.c

## Purpose
This positive test checks simple thread-lifetime synchronization: parent accesses global `x`, child accesses it, parent joins, then parent accesses it again without a race.

## Important APIs/Data Structures
Global `int x` is incremented by the parent and child. `child_fn()` performs one increment.

## Control Flow
`main()` increments `x`, creates the child, joins it, then increments `x` again after the join edge.

## Dependencies
It depends on pthreads and standard error handling.

## Integration Points
This is a baseline for Helgrind's thread segment handling around create/join dependencies.

## Risks
Adding a parent access before the join after child creation would create a race and invalidate the test.

## Test/Build Signals
Expected Helgrind output is clean despite unsynchronized-looking accesses because join orders them.
