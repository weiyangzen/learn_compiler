# Research: sources/valgrind/drd/tests/hold_lock.c

## Purpose
DRD regression source `hold_lock.c` focuses on the concurrency pattern implied by its name and supplies a concrete workload for the Valgrind test harness.

## Important APIs/Data Structures
types/classes: `timespec`; functions/methods: `delay_ms`, `main`; macros/constants: `_GNU_SOURCE`; state variables: `main`, `interval`, `optchar`, `mutex`, `mutexattr`, `rwlock`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `delay_ms`, `main`.

## Dependencies
includes `<assert.h>`, `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`, `<time.h>`, `<unistd.h>`; uses pthread, pthread rwlocks.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.

## Risks
timing-dependent sleeps can make race exposure or ordering nondeterministic on slow hosts.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.
