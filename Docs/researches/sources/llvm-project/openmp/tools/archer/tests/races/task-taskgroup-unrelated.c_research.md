# Research: sources/llvm-project/openmp/tools/archer/tests/races/task-taskgroup-unrelated.c

## Purpose

intentional race demonstrating an unrelated taskgroup does not order all task accesses.

## Important APIs and Data Structures

OpenMP constructs in the pragmas listed below, Archer lit substitutions, optional `ompt/ompt-signal.h`, and FileCheck expectations. Declared functions/classes/tests include `test`, `main`. OpenMP pragmas include `omp parallel num_threads(8) shared(var, a)`, `omp master`, `omp task shared(var, a)`, `omp taskgroup`, `omp task if (0)`.

## Control Flow

the source coordinates execution with OMPT signals while leaving conflicting shared accesses unordered.

## Dependencies

Includes: `"ompt/ompt-signal.h"`, `<omp.h>`, `<stdio.h>`, `<unistd.h>`.

## Integration Points

Part of the libarcher lit suite configured by `tools/archer/tests/lit.cfg` and built through `check-libarcher`.

## Risks

This file is supposed to report a race. Adding synchronization, changing OMPT signal ordering, or weakening FileCheck patterns can turn it into a false pass/false failure.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile-and-run-race | FileCheck %s`; `RUN: %libarcher-compile-and-run-race-noserial | FileCheck %s` Feature/expectation directives: `REQUIRES: tsan` FileCheck signals include `CHECK: WARNING: ThreadSanitizer: data race`; `CHECK-NEXT:   {{(Write|Read)}} of size 4`; `CHECK-NEXT: #0 {{.*}}task-taskgroup-unrelated.c:47`; `CHECK:   Previous write of size 4`; `CHECK-NEXT: #0 {{.*}}task-taskgroup-unrelated.c:29`; ...
