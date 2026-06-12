# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_for_schedule_static_3.c

## Purpose

validate `schedule(static, chunk_size)` assigns fixed-size chunks round-robin across threads.

## Important APIs and Data Structures

`#pragma omp for nowait schedule(static, chunk_size)`, `omp_get_num_threads()`, `omp_set_num_threads()`, `my_sleep()`, flush/critical synchronization, and a `tids` iteration-owner array. Declared functions/classes/tests include `test_omp_for_schedule_static_3`, `main`. OpenMP pragmas include `omp parallel shared(tids,counter)`, `omp single`, `omp parallel shared(tids)`, `omp for nowait schedule(static,chunk_size)`, `omp flush(maxiter)`, `omp critical`, `omp flush(maxiter,notout)`, `omp flush(maxiter,notout)`, `omp parallel`, `omp for schedule(static) nowait`, `omp for schedule(static) nowait`.

## Control Flow

The test records the owner thread for each iteration, uses progress/sleep logic to expose chunk order, appends an end sentinel, and scans the owner array to ensure thread ids advance modulo the thread count and non-final chunks have the requested size.

## Dependencies

Includes: `<stdio.h>`, `<stdlib.h>`, `"omp_testsuite.h"`, `"omp_my_sleep.h"`. Defines/macros: `CFSMAX_SIZE`, `MAX_TIME`, `SLEEPTIME`, `VERBOSE`.

## Integration Points

This is a libomp runtime lit test using `%libomp-compile` or `%libomp-compile-and-run` substitutions and the shared `omp_testsuite.h` harness.

## Risks

The checker assumes the OpenMP static chunk round-robin assignment. Timing helpers and flushes are used to avoid one thread racing too far ahead, but they also make the test sensitive to runtime scheduling and system load.

## Test and Build Signals

RUN directives: `RUN: %libomp-compile-and-run`
