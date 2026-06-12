# Research: sources/llvm-project/openmp/tools/archer/tests/task/task-taskgroup-nested.c

## Purpose

verify nested taskgroup synchronization is modeled correctly.

## Important APIs and Data Structures

OpenMP constructs in the pragmas listed below, Archer lit substitutions, optional `ompt/ompt-signal.h`, and FileCheck expectations. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel num_threads(2) shared(var, a)`, `omp master`, `omp taskgroup`, `omp task`, `omp task shared(var, a)`.

## Control Flow

nested tasks and taskgroups coordinate shared state and expect no race.

## Dependencies

Includes: `<omp.h>`, `<stdio.h>`, `<unistd.h>`, `"ompt/ompt-signal.h"`.

## Integration Points

Part of the libarcher lit suite configured by `tools/archer/tests/lit.cfg` and built through `check-libarcher`.

## Risks

False positives indicate Archer missed an OpenMP synchronization edge; false negatives in this safe test would usually come from the test accidentally introducing an unordered access outside the intended pattern.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile-and-run | FileCheck %s` Feature/expectation directives: `REQUIRES: tsan` FileCheck signals include `CHECK-NOT: ThreadSanitizer: data race`; `CHECK-NOT: ThreadSanitizer: reported`; `CHECK: DONE`
