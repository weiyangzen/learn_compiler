# Research: sources/llvm-project/openmp/tools/archer/tests/reduction/parallel-reduction-nowait.c

## Purpose

verify Archer handles a `nowait` worksharing reduction followed by another reduction safely.

## Important APIs and Data Structures

OpenMP constructs in the pragmas listed below, Archer lit substitutions, optional `ompt/ompt-signal.h`, and FileCheck expectations. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel num_threads(5) reduction(+ : var)`, `omp for schedule(static) nowait reduction(+ : sum1)`, `omp for schedule(static) reduction(+ : sum2)`.

## Control Flow

inside a parallel reduction region, two `for` reductions execute with and without nowait and must not produce false TSan races.

## Dependencies

Includes: `<omp.h>`, `<stdio.h>`.

## Integration Points

Part of the libarcher lit suite configured by `tools/archer/tests/lit.cfg` and built through `check-libarcher`.

## Risks

False positives indicate Archer missed an OpenMP synchronization edge; false negatives in this safe test would usually come from the test accidentally introducing an unordered access outside the intended pattern.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile-and-run | FileCheck %s` Feature/expectation directives: `REQUIRES: tsan` FileCheck signals include `CHECK-NOT: ThreadSanitizer: data race`; `CHECK-NOT: ThreadSanitizer: reported`; `CHECK: DONE`
