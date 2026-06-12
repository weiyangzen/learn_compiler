# Research: sources/valgrind/drd/tests/omp_prime.c

## Purpose
OpenMP regression workload for `prime`, used to check DRD behavior with compiler-generated parallel runtime synchronization.

## Important APIs/Data Structures
functions/methods: `is_prime`, `main`; state variables: `is_prime`, `i`, `bound`, `main`, `total`, `trace_total`, `silent`, `n`, `num_threads`, `optchar`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `is_prime`, `main`.

## Dependencies
includes `<assert.h>`, `<math.h>`, `<omp.h>`, `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`, `"../../drd/drd.h"`; uses OpenMP, DRD annotations/client requests.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `omp_prime_CFLAGS            = $(AM_CFLAGS) -fopenmp`; `omp_prime_LDFLAGS           = -fopenmp`.

## Risks
OpenMP runtime implementations can change synchronization internals and expected reports; client annotations must remain paired and correctly scoped or they can hide real races or create false positives.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `omp_prime_CFLAGS            = $(AM_CFLAGS) -fopenmp`; `omp_prime_LDFLAGS           = -fopenmp`.
