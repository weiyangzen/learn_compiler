# Research: sources/valgrind/drd/tests/annotate_rwlock.c

## Purpose
Exercises DRD/Helgrind annotation handling for `rwlock` scenarios, verifying that client requests create or suppress synchronization/race reports as intended.

## Important APIs/Data Structures
types/classes: `typedef struct`; functions/methods: `rwlock_init`, `rwlock_destroy`, `rwlock_rdlock`, `rwlock_wrlock`, `rwlock_unlock`, `thread_func`, `main`; macros/constants: `_GNU_SOURCE`; state variables: `locked`, `writer_count`, `reader_count`, `s_counter`, `i`, `sum`, `main`, `thread_count`, `tid`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `rwlock_init`, `rwlock_destroy`, `rwlock_rdlock`, `rwlock_wrlock`, `rwlock_unlock`, `thread_func`, `main`.

## Dependencies
includes `<assert.h>`, `<pthread.h>`, `<stdio.h>`, `<unistd.h>`, `"../../config.h"`, `"../../drd/drd.h"`; uses pthread, DRD annotations/client requests.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.

## Risks
timing-dependent sleeps can make race exposure or ordering nondeterministic on slow hosts; client annotations must remain paired and correctly scoped or they can hide real races or create false positives.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.
