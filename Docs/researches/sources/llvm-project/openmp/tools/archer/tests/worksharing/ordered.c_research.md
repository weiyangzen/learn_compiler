# Research: sources/llvm-project/openmp/tools/archer/tests/worksharing/ordered.c

## Purpose

verify ordered worksharing regions are modeled as synchronization by Archer.

## Important APIs and Data Structures

OpenMP constructs in the pragmas listed below, Archer lit substitutions, optional `ompt/ompt-signal.h`, and FileCheck expectations. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel for ordered num_threads(NUM_THREADS) shared(var)`, `omp ordered`.

## Control Flow

an ordered parallel loop updates shared `var` in iteration order and should not race.

## Dependencies

Includes: `<omp.h>`, `<stdio.h>`. Defines/macros: `NUM_THREADS`.

## Integration Points

Part of the libarcher lit suite configured by `tools/archer/tests/lit.cfg` and built through `check-libarcher`.

## Risks

False positives indicate Archer missed an OpenMP synchronization edge; false negatives in this safe test would usually come from the test accidentally introducing an unordered access outside the intended pattern.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile-and-run | FileCheck %s` Feature/expectation directives: `REQUIRES: tsan` FileCheck signals include `CHECK-NOT: ThreadSanitizer: data race`; `CHECK-NOT: ThreadSanitizer: reported`; `CHECK: DONE`
