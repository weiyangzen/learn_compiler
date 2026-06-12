# Research: sources/llvm-project/openmp/runtime/test/worksharing/sections/omp_parallel_sections_firstprivate.c

## Purpose

validate `parallel sections firstprivate` copies initial values into each section.

## Important APIs and Data Structures

OpenMP `sections`/`section` pragmas, data-sharing clauses named in the filename, shared counters or reduction variables, and the `omp_testsuite.h` repetition harness. Declared functions/classes/tests include `test_omp_parallel_sections_firstprivate`, `main`. OpenMP pragmas include `omp parallel sections firstprivate(sum0)`, `omp section`, `omp critical`, `omp section`, `omp critical`, `omp section`, `omp critical`.

## Control Flow

Each section mutates its firstprivate copy and contributes to a final check that the original variable was not overwritten.

## Dependencies

Includes: `<stdio.h>`, `"omp_testsuite.h"`.

## Integration Points

This is a libomp runtime worksharing lit test using `%libomp-compile-and-run` and shared testsuite helpers.

## Risks

Section assignment to threads is implementation-defined, so these tests should assert clause semantics rather than a specific worker-to-section mapping.

## Test and Build Signals

RUN directives: `RUN: %libomp-compile-and-run`
