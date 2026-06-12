# Research: sources/llvm-project/openmp/tools/archer/tests/races/lock-unrelated.c

## Purpose

intentional race showing different locks do not protect the same shared variable.

## Important APIs and Data Structures

OpenMP constructs in the pragmas listed below, Archer lit substitutions, optional `ompt/ompt-signal.h`, and FileCheck expectations. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel num_threads(8) shared(var)`.

## Control Flow

two code paths access shared state under unrelated locks and FileCheck expects a TSan race.

## Dependencies

Includes: `<omp.h>`, `<stdio.h>`.

## Integration Points

Part of the libarcher lit suite configured by `tools/archer/tests/lit.cfg` and built through `check-libarcher`.

## Risks

This file is supposed to report a race. Adding synchronization, changing OMPT signal ordering, or weakening FileCheck patterns can turn it into a false pass/false failure.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile-and-run-race | FileCheck %s`; `RUN: %libarcher-compile-and-run-race-noserial | FileCheck %s` Feature/expectation directives: `REQUIRES: tsan` FileCheck signals include `CHECK: WARNING: ThreadSanitizer: data race`; `CHECK-NEXT:   {{(Write|Read)}} of size 4`; `CHECK-NEXT: #0 {{.*}}lock-unrelated.c:31`; `CHECK:   Previous write of size 4`; `CHECK-NEXT: #0 {{.*}}lock-unrelated.c:31`; ...
