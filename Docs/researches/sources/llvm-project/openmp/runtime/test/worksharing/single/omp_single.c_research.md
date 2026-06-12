# Research: sources/llvm-project/openmp/runtime/test/worksharing/single/omp_single.c

## Purpose

validate baseline OpenMP `single` worksharing semantics: for each loop iteration in a parallel region, exactly one thread should execute the `single` block, and the construct should complete with the default synchronization semantics intact.

## Important APIs and Data Structures

`test_omp_single()` is the core test routine and `main()` repeats it through the testsuite harness. The important state is `nr_threads_in_single`, which detects more than one active executor inside the `single` block, `nr_iterations`, which counts how many single executions occurred, and `result`, which accumulates any violation. OpenMP pragmas include `omp parallel private(i)`, `omp single`, and two `omp flush` directives around the single-entry counter update.

## Control Flow

The test initializes all counters, enters a parallel region, and has every thread iterate `LOOPCOUNT` times. On each iteration, the `single` construct chooses one executor. That executor increments `nr_threads_in_single`, increments `nr_iterations`, decrements `nr_threads_in_single`, and adds the remaining active count into `result`. Correct behavior leaves `result == 0` and `nr_iterations == LOOPCOUNT`, proving there was one single execution per logical iteration and no overlapping single executors.

## Dependencies

Includes: `<stdio.h>`, `"omp_testsuite.h"`. The testsuite header supplies `LOOPCOUNT`, `REPETITIONS`, and the OpenMP runtime declarations used across these runtime tests.

## Integration Points

This is a libomp runtime worksharing lit test using `%libomp-compile-and-run` and shared testsuite helpers. It is the baseline `single` test alongside more specialized variants in the same directory for `copyprivate`, `nowait`, and `private`.

## Risks

The flushes make the single-entry counter visible enough for the intended overlap check, but the test still depends on the OpenMP runtime's `single` selection and implicit barrier behavior. A missing barrier or incorrect single bookkeeping can show up as an iteration-count mismatch or a nonzero overlap result.

## Test and Build Signals

RUN directives: `RUN: %libomp-compile-and-run`
