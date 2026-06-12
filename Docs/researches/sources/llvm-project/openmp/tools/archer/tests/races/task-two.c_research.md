# Research: sources/llvm-project/openmp/tools/archer/tests/races/task-two.c

## Purpose

intentional race involving tasks created inside a parallel loop.

## Important APIs and Data Structures

OpenMP constructs in the pragmas listed below, Archer lit substitutions, optional `ompt/ompt-signal.h`, and FileCheck expectations. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel for num_threads(NUM_THREADS) shared(var)                  \`, `omp task shared(var) if (0) // the task is inlined an executed locally`.

## Control Flow

inlined/local tasks update shared `var` from multiple loop iterations and FileCheck accepts one or more TSan warnings.

## Dependencies

Includes: `<omp.h>`, `<stdio.h>`, `<unistd.h>`. Defines/macros: `NUM_THREADS`.

## Integration Points

Part of the libarcher lit suite configured by `tools/archer/tests/lit.cfg` and built through `check-libarcher`.

## Risks

This file is supposed to report a race. Adding synchronization, changing OMPT signal ordering, or weakening FileCheck patterns can turn it into a false pass/false failure.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile-and-run-race | FileCheck %s`; `RUN: %libarcher-compile-and-run-race-noserial | FileCheck %s` Feature/expectation directives: `REQUIRES: tsan` FileCheck signals include `CHECK: WARNING: ThreadSanitizer: data race`; `CHECK-NEXT:   {{(Write|Read)}} of size 4`; `CHECK-NEXT: #0 {{.*}}task-two.c:30`; `CHECK:   Previous write of size 4`; `CHECK-NEXT: #0 {{.*}}task-two.c:30`; ...
