# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_monotonic_schedule_set_get.c

## Purpose

validate the OpenMP 5.0 scheduling API for monotonic and nonmonotonic modifiers and task-local schedule state.

## Important APIs and Data Structures

`omp_get_schedule()`, `omp_set_schedule()`, modifier masks, atomics, parallel regions with `num_threads(3)`, and runtime-scheduled `omp for` loops. Declared functions/classes/tests include `sched_has_modifiers`, `check_schedule`, `main`. OpenMP pragmas include `omp atomic`, `omp parallel num_threads(3) private(i)`, `omp for`, `omp atomic`, `omp parallel num_threads(3) private(i) shared(n_outer_set)`, `omp for`, `omp atomic`, `omp barrier`.

## Control Flow

The test checks the initial schedule, sets several modifier/base/chunk combinations, confirms `get` returns the last set value, then runs nested parallel cases to ensure schedules set inside parallel tasks do not leak into outer tasks.

## Dependencies

Includes: `<stdio.h>`, `"omp.h"`. Defines/macros: `_OMPIMP`, `NO_MODIFIERS`.

## Integration Points

This is a libomp runtime lit test using `%libomp-compile` or `%libomp-compile-and-run` substitutions and the shared `omp_testsuite.h` harness.

## Risks

The test relies on per-task schedule state rather than one global setting. Incorrect modifier masking or propagation across implicit tasks can make this fail without changing loop arithmetic.

## Test and Build Signals

RUN directives: `RUN: %libomp-compile-and-run`
