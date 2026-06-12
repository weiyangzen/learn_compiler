# Research: sources/llvm-project/openmp/tools/archer/tests/task/taskwait-depend.c

## Purpose

verify `taskwait depend(in: ...)` participates in dependency synchronization.

## Important APIs and Data Structures

OpenMP constructs in the pragmas listed below, Archer lit substitutions, optional `ompt/ompt-signal.h`, and FileCheck expectations. Declared functions/classes/tests include `foo`, `main`. OpenMP pragmas include `omp task depend(inout : x) shared(x, sem)`, `omp task shared(y, sem)`, `omp taskwait depend(in : x) // 1st taskwait`, `omp taskwait // 2nd taskwait`, `omp parallel num_threads(2)`, `omp single`.

## Control Flow

tasks update `x`/`y`; the dependent taskwait orders accesses and FileCheck expects no TSan report.

## Dependencies

Includes: `"ompt/ompt-signal.h"`, `<omp.h>`, `<stdio.h>`.

## Integration Points

Part of the libarcher lit suite configured by `tools/archer/tests/lit.cfg` and built through `check-libarcher`.

## Risks

False positives indicate Archer missed an OpenMP synchronization edge; false negatives in this safe test would usually come from the test accidentally introducing an unordered access outside the intended pattern.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile-and-run | FileCheck %s` Feature/expectation directives: `REQUIRES: tsan` FileCheck signals include `CHECK-NOT: ThreadSanitizer: data race`; `CHECK-NOT: ThreadSanitizer: reported`; `CHECK: y=1`
