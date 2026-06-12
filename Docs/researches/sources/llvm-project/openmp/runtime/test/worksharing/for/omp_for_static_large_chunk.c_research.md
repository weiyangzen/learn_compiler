# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_for_static_large_chunk.c

## Purpose

regression-test static schedule runtime calculations when the chunk size is extremely large relative to the loop trip count.

## Important APIs and Data Structures

`#pragma omp for schedule(static, chunk)`, command-line loop bounds/stride/chunk, `omp_get_max_threads()`, `qsort()`, and per-thread iteration recording buffers. Declared functions/classes/tests include `compare_ints`, `main`. OpenMP pragmas include `omp parallel num_threads(nthreads)`, `omp for schedule(static, chunk)`, `omp atomic`.

## Control Flow

The program parses loop parameters, counts expected iterations, records every executed iteration in per-thread slots, flattens and sorts the observed iterations, then checks both the count and exact sequence against the mathematical loop.

## Dependencies

Includes: `<stdio.h>`, `<stdlib.h>`, `"omp_testsuite.h"`. Defines/macros: `DEBUG_OUTPUT`.

## Integration Points

This is a libomp runtime lit test using `%libomp-compile` or `%libomp-compile-and-run` substitutions and the shared `omp_testsuite.h` harness.

## Risks

The RUN uses `chunk=1000000000`; integer overflow or runtime dispatch calculations that multiply by chunk can miss iterations. The file is XFAIL for gcc because GCC codegen does not route this static scheduling case through the libomp runtime.

## Test and Build Signals

RUN directives: `RUN: %libomp-compile`; `RUN: env OMP_NUM_THREADS=4 %libomp-run 5 5005 500 1000000000` Feature/expectation directives: `XFAIL: gcc`
