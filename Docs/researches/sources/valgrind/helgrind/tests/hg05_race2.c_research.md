# Research: sources/valgrind/helgrind/tests/hg05_race2.c

## Purpose
This race test targets symbolic address reporting for nested structure fields.

## Important APIs/Data Structures
`struct foo` contains an array `poot[11]` of nested `struct bar`, which contains `plop[22]` and `biff`. Both threads increment `f->poot[5].plop[11]`.

## Control Flow
`main()` creates a stack `struct foo`, starts one thread, sleeps, starts another thread over the same address, and joins both. Each thread increments the same nested field without locking.

## Dependencies
It depends on pthreads and sleep.

## Integration Points
The test validates Helgrind's race detection and address-description path for structured stack objects.

## Risks
Debug information and compiler layout can affect the quality of symbolic field reporting, even though the race itself is simple.

## Test/Build Signals
Expected stderr should identify a race at or near the nested field access.
