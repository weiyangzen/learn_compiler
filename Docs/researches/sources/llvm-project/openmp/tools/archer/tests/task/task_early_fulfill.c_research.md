# Research: sources/llvm-project/openmp/tools/archer/tests/task/task_early_fulfill.c

## Purpose

test detached task fulfillment before `taskwait` in an Archer/TSan build.

## Important APIs and Data Structures

`#pragma omp task detach(event) if(0)`, `omp_fulfill_event()`, `#pragma omp taskwait`, OpenMP 5.0 compile flag, and compiler UNSUPPORTED/XFAIL annotations. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel`, `omp master`, `omp task detach(event) if (0)`, `omp taskwait`.

## Control Flow

A master creates an undeferred detached task, fulfills the event early, then waits; successful execution demonstrates the tool/runtime do not mishandle early fulfillment.

## Dependencies

Includes: `<omp.h>`, `<stdio.h>`.

## Integration Points

Part of the Archer lit test suite and run through `%libarcher-*` substitutions.

## Risks

Compiler OpenMP-version support and runtime OMPT/TSan behavior are the sensitive points for this test.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile -fopenmp-version=50 && env OMP_NUM_THREADS='3' \`; `RUN:    %libarcher-run` Feature/expectation directives: `UNSUPPORTED: gcc-4, gcc-5, gcc-6, gcc-7, gcc-8, gcc-9, gcc-10`; `XFAIL: gcc-11, gcc-12`; `UNSUPPORTED: clang-10, clang-9, clang-8, clang-7`; `UNSUPPORTED: icc`; `REQUIRES: tsan`
