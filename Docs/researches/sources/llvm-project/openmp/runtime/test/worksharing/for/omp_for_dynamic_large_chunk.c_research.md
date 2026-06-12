# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_for_dynamic_large_chunk.c

## Purpose
This C runtime test belongs to the OpenMP worksharing loop scheduling and collapse behavior area. It tests dynamic scheduling with a chunk size larger than the iteration space.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_testsuite`, `omp_get_max_threads`, `omp_get_num_threads`. OpenMP clauses/directive keywords exercised: `parallel`, `for`, `schedule`.

## Control Flow
Entry/helper functions observed: `main`. The control path configures an OpenMP worksharing loop, records per-iteration effects or per-thread counts, and returns failure if scheduling, ordering, collapse, or data-sharing semantics differ from expectations. Key OpenMP directives encountered: `#pragma omp parallel num_threads(nthreads)`, `#pragma omp single`, `#pragma omp for schedule(dynamic, chunk)`.

## Dependencies
Includes: `#include <stdio.h>`, `#include <stdlib.h>`, `#include "omp_testsuite.h"`. Run-time environment variables from lit commands: `OMP_WAIT_POLICY`, `OMP_NUM_THREADS`.

## Integration Points
Integrates with libomp loop dispatch, scheduling, ordered/doacross, and collapse handling. Lit execution is described by `%libomp-compile` `env OMP_WAIT_POLICY=passive OMP_NUM_THREADS=32 %libomp-run 0 134217728 1 134217728`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results. Scheduling policy and environment variables are part of the contract, so host load or runtime throttling changes can expose nondeterminism.

## Test/Build Signals
Build/run lines: `%libomp-compile` `env OMP_WAIT_POLICY=passive OMP_NUM_THREADS=32 %libomp-run 0 134217728 1 134217728`. Constraints: No explicit `REQUIRES`, `UNSUPPORTED`, or `XFAIL` constraints are declared. Runtime status/output literals were not summarized because source string literals are mostly diagnostic/trace text.
