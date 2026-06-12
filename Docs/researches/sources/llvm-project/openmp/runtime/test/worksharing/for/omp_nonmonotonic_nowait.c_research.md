# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_nonmonotonic_nowait.c

## Purpose

stress nonmonotonic dynamic scheduling when two worksharing loops may be active concurrently because of `nowait`.

## Important APIs and Data Structures

`#pragma omp parallel num_threads(2)`, two `#pragma omp for schedule(nonmonotonic:dynamic, C) nowait` loops, and arrays tracking loop progress. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel num_threads(8)`, `omp for schedule(nonmonotonic:dynamic,C) nowait`, `omp atomic`, `omp for schedule(nonmonotonic:dynamic,C) nowait`, `omp atomic`.

## Control Flow

Within one parallel region, each thread can leave the first loop without a barrier and start another nonmonotonic loop. The test checks that all iterations in both arrays were executed exactly as expected.

## Dependencies

Includes: `<stdio.h>`, `<omp.h>`. Defines/macros: `N`, `C`.

## Integration Points

This is a libomp runtime lit test using `%libomp-compile` or `%libomp-compile-and-run` substitutions and the shared `omp_testsuite.h` harness.

## Risks

This targets scheduler bookkeeping isolation between concurrent nowait loops. Shared dispatch state leakage can corrupt one loop while simple single-loop tests still pass.

## Test and Build Signals

RUN directives: `RUN: %libomp-compile-and-run`
