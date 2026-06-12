# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_parallel_for_private.c

## Purpose

verify `private` variables in a `parallel for` are isolated from the original variables and from other iterations.

## Important APIs and Data Structures

`#pragma omp parallel for private(...)`, `do_some_work()`, math checks, and `LOOPCOUNT`. Declared functions/classes/tests include `do_some_work`, `test_omp_parallel_for_private`, `main`. OpenMP pragmas include `omp parallel for reduction(+:sum) schedule(static,1) private(i) private(i2)`, `omp flush`, `omp flush`.

## Control Flow

The loop writes private variables while the outer values are checked after the region for unchanged state and valid computed results.

## Dependencies

Includes: `<stdio.h>`, `<math.h>`, `"omp_testsuite.h"`.

## Integration Points

This is a libomp runtime lit test using `%libomp-compile` or `%libomp-compile-and-run` substitutions and the shared `omp_testsuite.h` harness.

## Risks

Private storage bugs can be hidden if the compiler optimizes away simple values; the helper work broadens the live range.

## Test and Build Signals

RUN directives: `RUN: %libomp-compile-and-run`
