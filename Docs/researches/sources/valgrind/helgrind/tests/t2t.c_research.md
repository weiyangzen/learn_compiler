# Research: sources/valgrind/helgrind/tests/t2t.c

## Purpose
This test creates, locks, unlocks, and destroys many mutexes to stress Helgrind's lock-order acquisition graph data structures and performance.

## Important APIs/Data Structures
`Level` contains `pthread_mutex_t m[MANY]` plus optional delimiter mutex `d`. Global `level[LEVEL]` stores up to 100 levels. Statistic counters track init/lock/unlock/destroy calls.

## Control Flow
`main()` parses an optional loop count and repeatedly calls `doit()`. `doit()` parses `many` and `level` arguments, initializes all requested mutexes, locks them level-by-level, unlocks them, then destroys them while printing progress and counters.

## Dependencies
It depends on pthread mutex APIs, stdio, stdlib, and command-line arguments.

## Integration Points
The Makefile includes a `t2t_laog.vgtest`, using this program to shake LAOG behavior at scale rather than checking one fixed deadlock pattern.

## Risks
Large argument values can make the test expensive, though bounds enforce compile-time maxima. The `check` macro only prints errors and does not abort.

## Test/Build Signals
Expected stdout reports counts for initialized, locked, unlocked, and destroyed mutexes. Under Helgrind, performance and absence of internal failures are key signals.
