# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_for_schedule_runtime.c

## Purpose

verify `OMP_SCHEDULE` parsing and `schedule(runtime)` execution for standard and libomp-specific schedule names.

## Important APIs and Data Structures

`omp_get_schedule()`, `omp_sched_t`, `#pragma omp for schedule(runtime)`, command-line expected kind/chunk arguments, and `OMP_SCHEDULE` RUN variants for static, dynamic, guided, auto, trapezoidal, and static_steal. Declared functions/classes/tests include `test_omp_for_runtime`, `main`. OpenMP pragmas include `omp parallel`, `omp for schedule(runtime)`, `omp critical`.

## Control Flow

Each run sets `OMP_SCHEDULE`, passes the expected numeric kind and chunk size to `main`, confirms `omp_get_schedule()` returns those values, then executes a runtime-scheduled loop and checks the arithmetic sum.

## Dependencies

Includes: `<stdio.h>`, `<stdlib.h>`, `<math.h>`, `"omp_testsuite.h"`.

## Integration Points

This is a libomp runtime lit test using `%libomp-compile` or `%libomp-compile-and-run` substitutions and the shared `omp_testsuite.h` harness.

## Risks

The test bakes in runtime enum values, including extension values such as trapezoidal. Parser defaults for omitted chunk sizes are part of the expected behavior.

## Test and Build Signals

RUN directives: `RUN: %libomp-compile`; `RUN: env OMP_SCHEDULE=static %libomp-run 1 0`; `RUN: env OMP_SCHEDULE=static,10 %libomp-run 1 10`; `RUN: env OMP_SCHEDULE=dynamic %libomp-run 2 1`; `RUN: env OMP_SCHEDULE=dynamic,11 %libomp-run 2 11`; `RUN: env OMP_SCHEDULE=guided %libomp-run 3 1`; `RUN: env OMP_SCHEDULE=guided,12 %libomp-run 3 12`; `RUN: env OMP_SCHEDULE=auto %libomp-run 4 1`; ...
