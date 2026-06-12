# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_for_schedule_guided.c

## Purpose

exercise guided scheduling and verify the runtime hands out decreasing chunks that converge toward a stable minimum.

## Important APIs and Data Structures

`#pragma omp for nowait schedule(guided)`, `omp_get_num_threads()`, `omp_set_num_threads()`, `my_sleep()`, `#pragma omp flush`, and dynamically allocated `tids`/`chunksizes` arrays. Declared functions/classes/tests include `test_omp_for_schedule_guided`, `main`. OpenMP pragmas include `omp parallel`, `omp single`, `omp parallel shared(tids,maxiter)`, `omp for nowait schedule(guided)`, `omp flush(maxiter)`, `omp critical`, `omp flush(maxiter,notout)`, `omp flush(maxiter,notout)`, `omp flush(maxiter,notout)`.

## Control Flow

The test forces at least two threads, runs a guided loop while recording the thread id for each iteration, uses sleeps/flushes to encourage interleaving, computes global chunk boundaries, and compares observed chunk sizes against the expected guided decrease based on remaining work and thread count.

## Dependencies

Includes: `<stdio.h>`, `<stdlib.h>`, `"omp_testsuite.h"`, `"omp_my_sleep.h"`. Defines/macros: `CFSMAX_SIZE`, `MAX_TIME`, `SLEEPTIME`.

## Integration Points

This is a libomp runtime lit test using `%libomp-compile` or `%libomp-compile-and-run` substitutions and the shared `omp_testsuite.h` harness.

## Risks

This is timing-sensitive because it uses sleeps and shared progress to shape interleaving. Rounding tolerance is only two iterations, so changes to guided scheduling formulas can produce failures even if all iterations execute once.

## Test and Build Signals

RUN directives: `RUN: %libomp-compile-and-run`
