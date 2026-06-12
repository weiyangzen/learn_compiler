# Research: sources/valgrind/helgrind/tests/hg01_all_ok.c

## Purpose
This is a positive Helgrind sanity test where all shared state and heap ownership transitions are protected by one mutex.

## Important APIs/Data Structures
The test uses static mutex `mx`, static `int shared`, and static heap pointer `ptr`. `breakme()` touches `ptr` only when `shared == 1`, and `th()` performs all shared operations under `mx`.

## Control Flow
`main()` briefly locks/unlocks `mx` to avoid unrelated dynamic-linker noise, creates two worker threads, and joins them. The first worker allocates and initializes memory; the second frees it; both actions occur under the mutex.

## Dependencies
It depends on pthread mutexes, malloc/free, and `memset`.

## Integration Points
This file provides a no-error baseline for Helgrind's mutex and heap-access modeling.

## Risks
If `breakme()` or heap operations are moved outside the mutex, the test becomes a race. The order of first and second worker is controlled by `shared` under lock, not by thread identity.

## Test/Build Signals
Expected Helgrind stderr is clean for races and lock-order errors.
