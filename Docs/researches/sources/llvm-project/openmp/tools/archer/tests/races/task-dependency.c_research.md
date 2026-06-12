# Research: sources/llvm-project/openmp/tools/archer/tests/races/task-dependency.c

## Purpose

intentional task race caused by a missing `depend(in: var)` edge.

## Important APIs and Data Structures

OpenMP constructs in the pragmas listed below, Archer lit substitutions, optional `ompt/ompt-signal.h`, and FileCheck expectations. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel num_threads(8) shared(var, a)`, `omp master`, `omp task shared(var, a, b) depend(out : var)`, `omp task shared(a) depend(in : var)`, `omp task shared(var, b) // depend(in: var) is missing here!`.

## Control Flow

one task writes `var`, another unsafely writes it after waiting only on OMPT signal state, so TSan should report a race.

## Dependencies

Includes: `"ompt/ompt-signal.h"`, `<omp.h>`, `<stdio.h>`, `<unistd.h>`.

## Integration Points

Part of the libarcher lit suite configured by `tools/archer/tests/lit.cfg` and built through `check-libarcher`.

## Risks

This file is supposed to report a race. Adding synchronization, changing OMPT signal ordering, or weakening FileCheck patterns can turn it into a false pass/false failure.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile-and-run-race | FileCheck %s`; `RUN: %libarcher-compile-and-run-race-noserial | FileCheck %s` Feature/expectation directives: `REQUIRES: tsan` FileCheck signals include `CHECK: WARNING: ThreadSanitizer: data race`; `CHECK-NEXT:   {{(Write|Read)}} of size 4`; `CHECK-NEXT: #0 {{.*}}task-dependency.c:43`; `CHECK:   Previous write of size 4`; `CHECK-NEXT: #0 {{.*}}task-dependency.c:30`; ...
