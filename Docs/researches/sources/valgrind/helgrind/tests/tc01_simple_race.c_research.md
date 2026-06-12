# Research: sources/valgrind/helgrind/tests/tc01_simple_race.c

## Purpose
This is the simplest Helgrind race test: parent and child both increment a global integer with no synchronization.

## Important APIs/Data Structures
Global `int x` is accessed by `child_fn()` and `main()`. The program uses `pthread_create`, `nanosleep`, and `pthread_join`.

## Control Flow
`main()` starts the child, sleeps briefly to make ordering repeatable, increments `x`, then joins. The child increments `x` immediately.

## Dependencies
It depends on pthreads, stdio, stdlib, and nanosleep via the visible `timespec` initializer.

## Integration Points
This is a baseline expected-race test for Helgrind's data-race reporting.

## Risks
The sleep is for deterministic reporting, not synchronization. Removing it may still race but could change history ordering.

## Test/Build Signals
Expected stderr reports a race on global `x`.
