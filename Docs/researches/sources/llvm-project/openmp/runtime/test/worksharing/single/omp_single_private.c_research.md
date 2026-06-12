# Research: sources/llvm-project/openmp/runtime/test/worksharing/single/omp_single_private.c

## Purpose

verify variables declared `private` on `single` do not reuse threadprivate outer state incorrectly.

## Important APIs and Data Structures

`#pragma omp single private(...)`, threadprivate `myit` and `myresult`, and shared result checks. Declared functions/classes/tests include `test_omp_single_private`, `main`. OpenMP pragmas include `omp threadprivate(myit)`, `omp threadprivate(myresult)`, `omp parallel private(i)`, `omp single private(nr_threads_in_single) nowait`, `omp flush`, `omp flush`, `omp critical`.

## Control Flow

The single body writes private state and the test confirms threadprivate globals outside the single region retain expected values.

## Dependencies

Includes: `<stdio.h>`, `"omp_testsuite.h"`.

## Integration Points

This is a libomp runtime worksharing lit test using `%libomp-compile-and-run` and shared testsuite helpers.

## Risks

Single-region tests are sensitive to implicit barrier/copyprivate semantics and to threadprivate state when used.

## Test and Build Signals

RUN directives: `RUN: %libomp-compile-and-run`
