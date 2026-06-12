# Research: sources/valgrind/drd/tests/annotate_sem.c

## Purpose
Exercises DRD/Helgrind annotation handling for `sem` scenarios, verifying that client requests create or suppress synchronization/race reports as intended.

## Important APIs/Data Structures
types/classes: `typedef struct`, `timespec`; functions/methods: `sem_init`, `sem_destroy`, `sem_wait`, `sem_post`, `main`; macros/constants: `THREADS`, `ITERATIONS`; state variables: `s_sem`, `main`, `tid`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `sem_init`, `sem_destroy`, `sem_wait`, `sem_post`, `main`.

## Dependencies
includes `<assert.h>`, `<pthread.h>`, `<stdio.h>`, `"../../config.h"`, `"../../drd/drd.h"`; uses pthread, POSIX semaphores, DRD annotations/client requests.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `annotate_sem_CFLAGS         = $(AM_CFLAGS) @FLAG_W_NO_UNUSED_BUT_SET_VARIABLE@`.

## Risks
timing-dependent sleeps can make race exposure or ordering nondeterministic on slow hosts; client annotations must remain paired and correctly scoped or they can hide real races or create false positives.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `annotate_sem_CFLAGS         = $(AM_CFLAGS) @FLAG_W_NO_UNUSED_BUT_SET_VARIABLE@`.
