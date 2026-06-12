# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_for_collapse.c

## Purpose
This C runtime test belongs to the OpenMP worksharing loop scheduling and collapse behavior area. It validates collapsed worksharing loop execution, including rectangular and non-rectangular iteration spaces.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_testsuite`. OpenMP clauses/directive keywords exercised: `parallel`, `for`, `private`, `schedule`, `collapse`, `ordered`.

## Control Flow
Entry/helper functions observed: `check_i_islarger`, `test_omp_for_collapse`, `main`. The control path configures an OpenMP worksharing loop, records per-iteration effects or per-thread counts, and returns failure if scheduling, ordering, collapse, or data-sharing semantics differ from expectations. Key OpenMP directives encountered: `#pragma omp parallel`, `#pragma omp for private(i,j) schedule(static,1) collapse(2) ordered`, `#pragma omp ordered`, `#pragma omp critical`.

## Dependencies
Includes: `#include <stdio.h>`, `#include <math.h>`, `#include "omp_testsuite.h"`.

## Integration Points
Integrates with libomp loop dispatch, scheduling, ordered/doacross, and collapse handling. Lit execution is described by `%libomp-compile-and-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results.

## Test/Build Signals
Build/run lines: `%libomp-compile-and-run`. Constraints: No explicit `REQUIRES`, `UNSUPPORTED`, or `XFAIL` constraints are declared.
