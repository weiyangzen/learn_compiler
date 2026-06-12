# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_parallel_for_firstprivate.c

## Purpose

verify `parallel for firstprivate` gives each worker a private copy initialized from the original value.

## Important APIs and Data Structures

`#pragma omp parallel for firstprivate(...)`, `LOOPCOUNT`, and a simple result predicate from `omp_testsuite.h`. Declared functions/classes/tests include `test_omp_parallel_for_firstprivate`, `main`. OpenMP pragmas include `omp parallel for reduction(+:sum) private(i) firstprivate(i2)`.

## Control Flow

The loop mutates the firstprivate variable inside each iteration and checks that the original shared variable remains unchanged after the parallel loop.

## Dependencies

Includes: `<stdio.h>`, `"omp_testsuite.h"`.

## Integration Points

This is a libomp runtime lit test using `%libomp-compile` or `%libomp-compile-and-run` substitutions and the shared `omp_testsuite.h` harness.

## Risks

Failures usually indicate incorrect data-sharing attribute lowering rather than scheduling. The test is intentionally small but depends on the compiler/runtime honoring firstprivate initialization.

## Test and Build Signals

RUN directives: `RUN: %libomp-compile-and-run`
