# Research: sources/valgrind/helgrind/tests/bar_trivial.c

## Purpose
This is a minimal positive pthread barrier test. It verifies that Helgrind recognizes `pthread_barrier_wait` as a synchronization edge and therefore does not report a race on a shared counter updated on opposite sides of the barrier.

## Important APIs/Data Structures
The program has global `int x` and global `pthread_barrier_t bar`. The main APIs are `pthread_barrier_init`, `pthread_create`, `pthread_barrier_wait`, `pthread_join`, and `pthread_barrier_destroy`.

## Control Flow
Two threads run `child_fn`. Thread 1 increments `x` before the barrier; thread 0 increments `x` after the barrier. `main()` initializes the barrier for two participants, starts and joins both threads, destroys the barrier, and prints `x`.

## Dependencies
It depends on pthread barrier support and standard assertions. The one-second sleep in workers keeps both threads alive long enough for stable tool observation.

## Integration Points
`Makefile.am` adds it to `check_PROGRAMS` only with `HAVE_PTHREAD_BARRIER`. It pairs with `bar_bad.c` as the valid-use barrier baseline.

## Risks
If Helgrind misses barrier synchronization, it will report a false race on `x`. If a platform lacks barriers, the test must remain gated out.

## Test/Build Signals
The normal output is `x = 2` and no Helgrind race report. Build inclusion itself signals that configure detected pthread barriers.
