# Research: sources/valgrind/drd/tests/pth_detached_sem.c

## Purpose
Regression test for POSIX pthread behavior around `detached sem`, checking that DRD models the synchronization primitive and its misuse accurately.

## Important APIs/Data Structures
functions/methods: `increment_finished_count`, `thread_func1`, `thread_func2`, `main`; state variables: `s_sem`, `main`, `count1`, `count2`, `thread_arg`, `i`, `detachstate`, `attr`, `thread`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `increment_finished_count`, `thread_func1`, `thread_func2`, `main`.

## Dependencies
includes `<assert.h>`, `<pthread.h>`, `<semaphore.h>`, `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`; uses pthread, POSIX semaphores.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `pth_detached_sem_CFLAGS     = ${AM_CFLAGS} @FLAG_W_NO_DEPRECATED_DECLARATIONS@`.

## Risks
risk is mainly regression drift: changing the synchronization pattern can invalidate expected `.stderr.exp` or `.stdout.exp` files.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `pth_detached_sem_CFLAGS     = ${AM_CFLAGS} @FLAG_W_NO_DEPRECATED_DECLARATIONS@`.
