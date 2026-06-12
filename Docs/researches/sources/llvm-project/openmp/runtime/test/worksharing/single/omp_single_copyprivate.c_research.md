# Research: sources/llvm-project/openmp/runtime/test/worksharing/single/omp_single_copyprivate.c

## Purpose

validate `single copyprivate` broadcasts a private value from the single executor to other threads.

## Important APIs and Data Structures

`#pragma omp single copyprivate(j)`, `#pragma omp threadprivate(j)`, and optional debug output. Declared functions/classes/tests include `test_omp_single_copyprivate`, `main`. OpenMP pragmas include `omp threadprivate(j)`, `omp parallel num_threads(4)`, `omp single copyprivate(j)`, `omp barrier`, `omp critical`, `omp barrier`.

## Control Flow

The single executor writes `j`; at the single barrier, copyprivate propagates the value to each threadprivate instance, which is then checked.

## Dependencies

Includes: `"omp_testsuite.h"`. Defines/macros: `DEBUG_TEST`.

## Integration Points

This is a libomp runtime worksharing lit test using `%libomp-compile-and-run` and shared testsuite helpers.

## Risks

Single-region tests are sensitive to implicit barrier/copyprivate semantics and to threadprivate state when used.

## Test and Build Signals

RUN directives: `RUN: %libomp-compile-and-run`
