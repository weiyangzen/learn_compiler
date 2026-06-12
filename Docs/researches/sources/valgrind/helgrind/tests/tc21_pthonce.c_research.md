# Research: sources/valgrind/helgrind/tests/tc21_pthonce.c

## Purpose
This test checks Helgrind behavior around `pthread_once`: the once routine's write should be synchronized, while ordinary writes after the once call can still race.

## Important APIs/Data Structures
`welcome_once_block` is initialized with `PTHREAD_ONCE_INIT`. `unprotected1` is incremented only inside `welcome()`, and `unprotected2` is incremented by every child after `pthread_once`.

## Control Flow
`main()` creates two threads. `maybe_stall()` delays the second thread so thread 0 predictably runs the once routine first. Each child calls `pthread_once`, prints, increments `unprotected2`, and exits. `main()` joins and prints goodbye.

## Dependencies
It depends on pthread_once, pthreads, sleep, assertions, and stdio.

## Integration Points
The test distinguishes synchronization introduced by `pthread_once` from unrelated unsynchronized work in the same child function.

## Risks
The race count can vary with more than two threads, so the test intentionally uses two. Removing the stall would make expected diagnostics scheduling-sensitive.

## Test/Build Signals
Expected stdout includes one welcome line and two child lines; expected stderr reports the race on `unprotected2` but not on `unprotected1`.
