# Research: sources/llvm-project/openmp/tools/archer/tests/races/taskwait-depend.c

## Purpose

intentional race in a taskwait-depend scenario with one unordered variable.

## Important APIs and Data Structures

OpenMP constructs in the pragmas listed below, Archer lit substitutions, optional `ompt/ompt-signal.h`, and FileCheck expectations. Declared functions/classes/tests include `foo`, `main`. OpenMP pragmas include `omp task depend(inout : x) shared(x, sem)`, `omp task shared(y, sem)`, `omp taskwait depend(in : x) // 1st taskwait`, `omp taskwait // 2nd taskwait`, `omp parallel num_threads(2)`, `omp single`.

## Control Flow

the first taskwait orders one dependency while another task writes `y` without the required ordering.

## Dependencies

Includes: `"ompt/ompt-signal.h"`, `<omp.h>`, `<stdio.h>`.

## Integration Points

Part of the libarcher lit suite configured by `tools/archer/tests/lit.cfg` and built through `check-libarcher`.

## Risks

This file is supposed to report a race. Adding synchronization, changing OMPT signal ordering, or weakening FileCheck patterns can turn it into a false pass/false failure.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile-and-run-race | FileCheck %s`; `RUN: %libarcher-compile-and-run-race-noserial | FileCheck %s` Feature/expectation directives: `REQUIRES: tsan` FileCheck signals include `CHECK: WARNING: ThreadSanitizer: data race`; `CHECK-NEXT:   {{(Write|Read)}} of size 4`; `CHECK-NEXT: #0 {{.*}}taskwait-depend.c:42`; `CHECK:   Previous write of size 4`; `CHECK-NEXT: #0 {{.*}}taskwait-depend.c:35`; ...
