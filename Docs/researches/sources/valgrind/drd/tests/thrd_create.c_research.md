# Research: sources/valgrind/drd/tests/thrd_create.c

## Purpose
DRD regression source `thrd_create.c` focuses on the concurrency pattern implied by its name and supplies a concrete workload for the Valgrind test harness.

## Important APIs/Data Structures
functions/methods: `thread_entry`, `main`; state variables: `thread_entry`, `main`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `thread_entry`, `main`.

## Dependencies
includes `<stdio.h>`, `<threads.h>`; uses C11 threads.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `thrd_create_SOURCES	    = thrd_create.c`; `thrd_create_LDFLAGS          = -lstdthreads`.

## Risks
risk is mainly regression drift: changing the synchronization pattern can invalidate expected `.stderr.exp` or `.stdout.exp` files.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `thrd_create_SOURCES	    = thrd_create.c`; `thrd_create_LDFLAGS          = -lstdthreads`.
