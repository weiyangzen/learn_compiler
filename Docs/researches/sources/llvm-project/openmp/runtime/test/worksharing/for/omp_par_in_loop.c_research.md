# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_par_in_loop.c

## Purpose

exercise nested parallel regions created inside a long-running loop body.

## Important APIs and Data Structures

`#pragma omp parallel for`, nested `#pragma omp parallel`, `omp_get_thread_num()`, long integer loop bounds, and periodic inner parallel work. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel for schedule(nonmonotonic:dynamic,1)`, `omp parallel proc_bind(spread)`.

## Control Flow

The outer loop runs many iterations and periodically enters another parallel region to make sure nested parallel creation inside loop execution does not crash or corrupt control flow.

## Dependencies

Includes: `<stdlib.h>`, `<stdio.h>`, `<math.h>`, `<omp.h>`. Defines/macros: `TYPE`, `MAX_ITER`, `EVERY`.

## Integration Points

This is a libomp runtime lit test using `%libomp-compile` or `%libomp-compile-and-run` substitutions and the shared `omp_testsuite.h` harness.

## Risks

The loop count is large and uses a long type, so runtime overhead and compiler handling of nested teams are the main sensitivity points.

## Test and Build Signals

RUN directives: `RUN: %libomp-c99-compile-and-run`
