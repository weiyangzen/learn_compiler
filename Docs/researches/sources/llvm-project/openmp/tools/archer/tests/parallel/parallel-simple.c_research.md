# Research: sources/llvm-project/openmp/tools/archer/tests/parallel/parallel-simple.c

## Purpose

verify a simple synchronized OpenMP parallel pattern is clean under Archer.

## Important APIs and Data Structures

OpenMP constructs in the pragmas listed below, Archer lit substitutions, optional `ompt/ompt-signal.h`, and FileCheck expectations. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel num_threads(2) shared(var)`.

## Control Flow

the program coordinates shared writes in a parallel region and expects no TSan report.

## Dependencies

Includes: `<omp.h>`, `<stdio.h>`.

## Integration Points

Part of the libarcher lit suite configured by `tools/archer/tests/lit.cfg` and built through `check-libarcher`.

## Risks

False positives indicate Archer missed an OpenMP synchronization edge; false negatives in this safe test would usually come from the test accidentally introducing an unordered access outside the intended pattern.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile && env OMP_TOOL_VERBOSE_INIT=stderr %libarcher-run 2>&1 | FileCheck %s --check-prefixes CHECK,TSAN_ON`; `RUN: %clang-archer %openmp_flags %flags %s -o %t && env OMP_TOOL_VERBOSE_INIT=stderr %t 2>&1 | FileCheck %s --check-prefixes CHECK,TSAN_OFF` Feature/expectation directives: `REQUIRES: tsan` FileCheck signals include `CHECK-NOT: ThreadSanitizer: data race`; `CHECK-NOT: ThreadSanitizer: reported`; `CHECK-NOT: Warning: please export TSAN_OPTIONS`; `CHECK: DONE`
