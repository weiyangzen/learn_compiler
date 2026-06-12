# Research: sources/llvm-project/openmp/tools/archer/tests/parallel/parallel-nosuppression.c

## Purpose

exercise Archer execution without the normal TSan suppression wrapper.

## Important APIs and Data Structures

OpenMP constructs in the pragmas listed below, Archer lit substitutions, optional `ompt/ompt-signal.h`, and FileCheck expectations. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel num_threads(2) shared(var)`.

## Control Flow

the test is compiled and run with `%libarcher-compile-and-run-nosuppression` to check behavior when noninstrumented-module suppression is disabled.

## Dependencies

Includes: `<omp.h>`, `<stdio.h>`.

## Integration Points

Part of the libarcher lit suite configured by `tools/archer/tests/lit.cfg` and built through `check-libarcher`.

## Risks

False positives indicate Archer missed an OpenMP synchronization edge; false negatives in this safe test would usually come from the test accidentally introducing an unordered access outside the intended pattern.

## Test and Build Signals

RUN directives: `RUN: %libarcher-compile-and-run-nosuppression | FileCheck %s` Feature/expectation directives: `REQUIRES: tsan` FileCheck signals include `CHECK: Warning: please export TSAN_OPTIONS`; `CHECK: DONE`
