# Research: sources/llvm-project/openmp/tools/archer/tests/task/task_late_fulfill.c

## Purpose

test detached task fulfillment after a dependent task has been created, with one intentional race still expected.

## Important APIs and Data Structures

`#pragma omp task detach(event) depend(out: f_event)`, `omp_fulfill_event()`, dependent task, `taskwait`, sleeps, and FileCheck race expectations. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel`, `omp master`, `omp task detach(event) depend(out : f_event) shared(f_event)`, `omp task depend(in : f_event) shared(f_event, a, b)`, `omp taskwait`.

## Control Flow

The first task delays then fulfills the event; a dependent task uses that event ordering for one variable while another shared access remains intentionally unordered, so FileCheck rejects one location and expects another TSan race.

## Dependencies

Includes: `<omp.h>`, `<stdio.h>`, `<unistd.h>`.

## Integration Points

Part of the Archer lit test suite and run through `%libarcher-*` substitutions.

## Risks

Compiler OpenMP-version support and runtime OMPT/TSan behavior are the sensitive points for this test.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile -fopenmp-version=50 && env OMP_NUM_THREADS='3' \`; `RUN:   %libarcher-run-race | FileCheck %s` Feature/expectation directives: `UNSUPPORTED: gcc-4, gcc-5, gcc-6, gcc-7, gcc-8, gcc-9, gcc-10`; `XFAIL: gcc-11, gcc-12`; `UNSUPPORTED: clang-10, clang-9, clang-8, clang-7`; `UNSUPPORTED: icc`; `REQUIRES: tsan` FileCheck signals include `CHECK-NOT: #0 {{.*}}task_late_fulfill.c:37`; `CHECK: WARNING: ThreadSanitizer: data race`; `CHECK-NEXT:   {{(Write|Read)}} of size 4`; `CHECK-NEXT: #0 {{.*}}task_late_fulfill.c:33`; `CHECK:   Previous write of size 4`; ...
