# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_doacross.c

## Purpose
This C runtime test belongs to the OpenMP worksharing loop scheduling and collapse behavior area. It validates ordered doacross dependency behavior in worksharing loops.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_testsuite`, `omp_get_max_threads`, `omp_set_num_threads`. OpenMP clauses/directive keywords exercised: `parallel`, `shared`, `for`, `ordered`, `depend`. Important macros: `#define N 750`.

## Control Flow
Entry/helper functions observed: `test_doacross`, `main`. The control path configures an OpenMP worksharing loop, records per-iteration effects or per-thread counts, and returns failure if scheduling, ordering, collapse, or data-sharing semantics differ from expectations. Key OpenMP directives encountered: `#pragma omp parallel shared(m)`, `#pragma omp for ordered(2)`, `#pragma omp ordered depend(sink : row - 1, col) depend(sink : row, col - 1)`, `#pragma omp ordered depend(source)`.

## Dependencies
Includes: `#include <stdio.h>`, `#include <stdlib.h>`, `#include "omp_testsuite.h"`. Macros/configuration in the file include `#define N 750`.

## Integration Points
Integrates with libomp loop dispatch, scheduling, ordered/doacross, and collapse handling. Lit execution is described by `%libomp-compile-and-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results.

## Test/Build Signals
Build/run lines: `%libomp-compile-and-run`. Constraints: `XFAIL: gcc-4, gcc-5, clang-3.7, clang-3.8, icc-15, icc-16`.
