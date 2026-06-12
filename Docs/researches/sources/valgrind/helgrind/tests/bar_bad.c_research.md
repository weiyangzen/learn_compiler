# Research: sources/valgrind/helgrind/tests/bar_bad.c

## Purpose
This negative barrier test intentionally misuses pthread barriers so Helgrind reports degenerate barrier operations. It covers zero-count initialization, double initialization, reinitialization with waiters, destruction with waiters, and destruction of an uninitialized barrier-like memory block.

## Important APIs/Data Structures
The test uses heap-allocated `pthread_barrier_t` objects, `pthread_barrier_init`, `pthread_barrier_wait`, `pthread_barrier_destroy`, `pthread_cancel`, `nanosleep`, and `exit`. Helper thread functions are `child1`, `sleep1`, and `exit1`.

## Control Flow
`main()` walks through five bad scenarios, printing a heading before each. Sleeper and exit threads are used to prevent permanent hangs when a barrier operation blocks unexpectedly. The program exits directly to avoid cleaning up intentionally blocked threads.

## Dependencies
It depends on pthread barriers, pthread cancellation, standard allocation/string routines, `config.h`, and OS feature macros such as `VGO_freebsd`.

## Integration Points
`Makefile.am` builds it only under `HAVE_PTHREAD_BARRIER`. Expected stderr variants in `EXTRA_DIST` document platform differences for barrier misuse handling.

## Risks
The test is deliberately timing-sensitive and may hang if the rescue or exit thread is delayed too long. Some platforms crash or implement barrier destruction differently, which is why expected files are platform-specific.

## Test/Build Signals
Expected Helgrind output includes warnings for the bad barrier operations. A clean build requires pthread barrier support; runtime hangs indicate libc behavior outside the test's rescue assumptions.
