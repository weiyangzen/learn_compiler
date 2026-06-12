# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_scan_inscan_template.cpp

## Purpose

regression-test OpenMP `inscan` reductions inside C++ function templates with non-dependent element types.

## Important APIs and Data Structures

Template functions `test_exclusive<T>()` and `test_inclusive<T>()`, `#pragma omp parallel for reduction(inscan, + : sum)`, `#pragma omp scan exclusive/inclusive`, and FileCheck PASS lines. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel for reduction(inscan, + : sum)`, `omp scan exclusive(sum)`, `omp parallel for reduction(inscan, + : sum)`, `omp scan inclusive(sum)`.

## Control Flow

The program fills arrays, runs exclusive and inclusive prefix-scan templates, compares each element against sequential expectations, prints PASS/FAIL lines, and returns nonzero on any mismatch.

## Dependencies

Includes: `<cstdlib>`, `<numeric>`, `<stdio.h>`. Defines/macros: `N`.

## Integration Points

This is a libomp runtime lit test using `%libomp-compile` or `%libomp-compile-and-run` substitutions and the shared `omp_testsuite.h` harness.

## Risks

The source targets compiler/runtime interaction for dependent contexts. A compile-time DSA-stack regression may reject the code before runtime checks execute.

## Test and Build Signals

RUN directives: `RUN: %libomp-cxx-compile-and-run | FileCheck %s` FileCheck signals include `CHECK: exclusive: PASS`; `CHECK: inclusive: PASS`
