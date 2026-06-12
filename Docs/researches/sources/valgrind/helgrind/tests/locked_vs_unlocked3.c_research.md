# Research: sources/valgrind/helgrind/tests/locked_vs_unlocked3.c

## Purpose
This test checks held-lock reporting for recursive mutexes, including the count of recursive ownership when a race occurs against an unlocked access.

## Important APIs/Data Structures
Global recursive mutex `mx` protects `x` in `child_fn1()`, which locks it twice before writing. `child_fn2()` writes `x` without locking.

## Control Flow
`main()` creates a recursive mutex via `pthread_mutexattr_settype(PTHREAD_MUTEX_RECURSIVE)`, starts the unlocked writer and the double-locked writer, joins both, and destroys the mutex.

## Dependencies
It depends on `_GNU_SOURCE`, pthread mutex attributes, assertions, and sleep.

## Integration Points
Expected stderr includes recursive-lock held-count details, exercising Helgrind's lock display machinery.

## Risks
Different pthread implementations may name or type recursive mutex attributes differently, hence `_GNU_SOURCE` is required for older glibc.

## Test/Build Signals
Passing output reports a race on `x` and indicates the recursive mutex was held more than once by one thread.
