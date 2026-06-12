# Research: sources/llvm-project/openmp/tools/archer/tests/races/critical-unrelated.c

## Purpose

intentional race showing unrelated critical regions do not synchronize each other.

## Important APIs and Data Structures

OpenMP constructs in the pragmas listed below, Archer lit substitutions, optional `ompt/ompt-signal.h`, and FileCheck expectations. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel num_threads(8) shared(var)`, `omp critical`.

## Control Flow

shared writes are protected by different critical names/locks so Archer/TSan should report a data race.

## Dependencies

Includes: `<omp.h>`, `<stdio.h>`.

## Integration Points

Part of the libarcher lit suite configured by `tools/archer/tests/lit.cfg` and built through `check-libarcher`.

## Risks

This file is supposed to report a race. Adding synchronization, changing OMPT signal ordering, or weakening FileCheck patterns can turn it into a false pass/false failure.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile-and-run-race | FileCheck %s`; `RUN: %libarcher-compile-and-run-race-noserial | FileCheck %s` Feature/expectation directives: `REQUIRES: tsan` FileCheck signals include `CHECK: WARNING: ThreadSanitizer: data race`; `CHECK-NEXT:   {{(Write|Read)}} of size 4`; `CHECK-NEXT: #0 {{.*}}critical-unrelated.c:29`; `CHECK:   Previous write of size 4`; `CHECK-NEXT: #0 {{.*}}critical-unrelated.c:29`; ...
