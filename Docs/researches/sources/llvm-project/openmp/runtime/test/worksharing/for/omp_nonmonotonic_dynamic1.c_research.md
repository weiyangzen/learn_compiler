# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_nonmonotonic_dynamic1.c

## Purpose

verify nonmonotonic dynamic scheduling falls back to monotonic behavior when the number of threads exceeds the number of chunks.

## Important APIs and Data Structures

`OMP_SCHEDULE=nonmonotonic:dynamic,10`, `#pragma omp parallel for schedule(runtime)`, `omp_get_thread_num()`, and chunk-boundary checks over 100 iterations. Declared functions/classes/tests include `main`. OpenMP pragmas include `omp parallel for schedule(runtime)`.

## Control Flow

The loop records the owner for each iteration. After execution, the checker expects each 10-iteration chunk to be owned consistently and by successive thread ids for the fallback monotonic case.

## Dependencies

Includes: `<stdio.h>`, `<omp.h>`. Defines/macros: `ITERS`, `CHUNK`.

## Integration Points

This is a libomp runtime lit test using `%libomp-compile` or `%libomp-compile-and-run` substitutions and the shared `omp_testsuite.h` harness.

## Risks

The expected distribution is specific to the small number of chunks and the runtime fallback rule. A valid nonmonotonic implementation in other cases would not necessarily satisfy this pattern.

## Test and Build Signals

RUN directives: `RUN: %libomp-compile`; `RUN: env OMP_SCHEDULE=nonmonotonic:dynamic,10 %libomp-run`
