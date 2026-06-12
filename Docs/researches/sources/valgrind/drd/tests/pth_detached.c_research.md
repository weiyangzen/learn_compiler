# Research: sources/valgrind/drd/tests/pth_detached.c

## Purpose
Regression test for POSIX pthread behavior around `detached`, checking that DRD models the synchronization primitive and its misuse accurately.

## Important APIs/Data Structures
functions/methods: `increment_finished_count`, `thread_func1`, `thread_func2`, `main`; state variables: `s_finished_count`, `s_mutex`, `s_cond`, `main`, `count1`, `count2`, `i`, `detachstate`, `attr`, `thread`, `ret`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `increment_finished_count`, `thread_func1`, `thread_func2`, `main`.

## Dependencies
includes `<assert.h>`, `<limits.h>`, `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`; uses pthread.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.

## Risks
risk is mainly regression drift: changing the synchronization pattern can invalidate expected `.stderr.exp` or `.stdout.exp` files.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.
