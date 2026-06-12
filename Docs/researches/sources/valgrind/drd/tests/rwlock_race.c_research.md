# Research: sources/valgrind/drd/tests/rwlock_race.c

## Purpose
Regression test for reader/writer-lock behavior in `rwlock_race`, including protected accesses, type checking, or intentional races.

## Important APIs/Data Structures
types/classes: `timespec`; functions/methods: `sleep_ms`, `thread_func`, `main`; macros/constants: `_GNU_SOURCE`; state variables: `s_rwlock`, `s_racy`, `main`, `thread1`, `thread2`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `sleep_ms`, `thread_func`, `main`.

## Dependencies
includes `<pthread.h>`, `<stdio.h>`, `<unistd.h>`; uses pthread, pthread rwlocks, DRD annotations/client requests.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.

## Risks
timing-dependent sleeps can make race exposure or ordering nondeterministic on slow hosts; client annotations must remain paired and correctly scoped or they can hide real races or create false positives.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.
