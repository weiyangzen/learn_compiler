# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_for_schedule_dynamic.c

## Purpose

check `schedule(dynamic, 7)` dispatch chunk sizing for a worksharing `for` loop.

## Important APIs and Data Structures

`#pragma omp for schedule(dynamic, chunk_size)`, `omp_get_thread_num()`, `CFDMAX_SIZE`, and arrays that record the thread that executed each iteration. Declared functions/classes/tests include `test_omp_for_schedule_dynamic`, `main`. OpenMP pragmas include `omp parallel private(tid) shared(tids)`, `omp for schedule(dynamic,chunk_size)`.

## Control Flow

Each iteration stores its executing thread id. The post-pass compresses adjacent identical thread ids into apparent dispatch groups, then verifies intermediate groups are multiples of the requested chunk and the final group matches the remainder. A second RUN line repeats execution with `KMP_AFFINITY=compact,0`.

## Dependencies

Includes: `<stdio.h>`, `<omp.h>`, `<stdlib.h>`, `"omp_testsuite.h"`. Defines/macros: `CFDMAX_SIZE`.

## Integration Points

This is a libomp runtime lit test using `%libomp-compile` or `%libomp-compile-and-run` substitutions and the shared `omp_testsuite.h` harness.

## Risks

Adjacent dynamic chunks can be assigned to the same thread, so the checker accepts multiples of the chunk size instead of requiring one group per dispatch. Affinity and timing can change the observed grouping.

## Test and Build Signals

RUN directives: `RUN: %libomp-compile-and-run`; `RUN: env KMP_AFFINITY=compact,0 %libomp-run`
