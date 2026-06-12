# Research: sources/valgrind/drd/tests/fork.c

## Purpose
DRD regression source `fork.c` focuses on the concurrency pattern implied by its name and supplies a concrete workload for the Valgrind test harness.

## Important APIs/Data Structures
functions/methods: `main`; macros/constants: `NUM_THREADS`; state variables: `tid`, `main`, `serialize_fork`, `i`, `err`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `main`.

## Dependencies
includes `<stdio.h>`, `<pthread.h>`, `<stdlib.h>`, `<string.h>`, `<unistd.h>`, `<sys/wait.h>`; uses pthread, process/fork behavior.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.

## Risks
fork/thread interactions vary across platforms and libc implementations.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.
