# Research: sources/valgrind/helgrind/tests/pth_mempcpy_false_races.c

## Purpose
This reproducer documents false race reports caused by glibc internal `FILE *` state around concurrent `printf` calls. It has no intended client data race.

## Important APIs/Data Structures
There is a global `pthread_t thread` reused for two `pthread_create` calls. `thread2()` and `thread3()` print loops, while main prints a shorter loop.

## Control Flow
`main()` creates two printing threads, performs its own printing loop, and joins the last thread id stored in `thread`.

## Dependencies
It depends on pthreads and stdio internals. The comments reference KDE bugs 352130 and 450962.

## Integration Points
This test exercises Helgrind's handling or suppression expectations for libc-internal locking in stdio/mempcpy paths.

## Risks
Reusing a single `pthread_t` loses the first thread handle, so the process may exit without joining both children. The intended focus is false positives in library internals, not robust application threading.

## Test/Build Signals
Expected behavior is governed by the `.vgtest`; useful signals are absence or controlled presence of known false-race diagnostics rather than deterministic stdout ordering.
