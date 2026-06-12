# Research: sources/llvm-project/openmp/tools/archer/tests/task/task-barrier.c

## Purpose

verify task completion before an explicit barrier is modeled as synchronization.

## Important APIs and Data Structures

OpenMP constructs in the pragmas listed below, Archer lit substitutions, optional `ompt/ompt-signal.h`, and FileCheck expectations. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel num_threads(2) shared(var, a)`, `omp master`, `omp task shared(var)`, `omp barrier`, `omp master`.

## Control Flow

tasks update shared state before `#pragma omp barrier`; later reads should be race-free.

## Dependencies

Includes: `<omp.h>`, `<stdio.h>`, `<unistd.h>`, `"ompt/ompt-signal.h"`.

## Integration Points

Part of the libarcher lit suite configured by `tools/archer/tests/lit.cfg` and built through `check-libarcher`.

## Risks

False positives indicate Archer missed an OpenMP synchronization edge; false negatives in this safe test would usually come from the test accidentally introducing an unordered access outside the intended pattern.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile-and-run | FileCheck %s` Feature/expectation directives: `REQUIRES: tsan` FileCheck signals include `CHECK-NOT: ThreadSanitizer: data race`; `CHECK-NOT: ThreadSanitizer: reported`; `CHECK: DONE`
