# Research: sources/valgrind/drd/tests/omp_printf.c

## Purpose
OpenMP regression workload for `printf`, used to check DRD behavior with compiler-generated parallel runtime synchronization.

## Important APIs/Data Structures
functions/methods: `usage`, `main`; state variables: `main`, `i`, `optchar`, `silent`, `tid`, `num_iterations`, `num_threads`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `usage`, `main`.

## Dependencies
includes `<assert.h>`, `<omp.h>`, `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`; uses OpenMP.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `omp_printf_CFLAGS           = $(AM_CFLAGS) -fopenmp`; `omp_printf_LDFLAGS          = -fopenmp`.

## Risks
OpenMP runtime implementations can change synchronization internals and expected reports.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `omp_printf_CFLAGS           = $(AM_CFLAGS) -fopenmp`; `omp_printf_LDFLAGS          = -fopenmp`.
