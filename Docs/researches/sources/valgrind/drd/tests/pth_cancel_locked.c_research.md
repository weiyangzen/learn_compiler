# Research: sources/valgrind/drd/tests/pth_cancel_locked.c

## Purpose
Regression test for POSIX pthread behavior around `cancel locked`, checking that DRD models the synchronization primitive and its misuse accurately.

## Important APIs/Data Structures
functions/methods: `thread`, `main`; state variables: `s_cond`, `s_mutex1`, `s_mutex2`, `main`, `tid`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `thread`, `main`.

## Dependencies
includes `<assert.h>`, `<pthread.h>`, `<stdio.h>`; uses pthread.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.

## Risks
risk is mainly regression drift: changing the synchronization pattern can invalidate expected `.stderr.exp` or `.stdout.exp` files.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.
