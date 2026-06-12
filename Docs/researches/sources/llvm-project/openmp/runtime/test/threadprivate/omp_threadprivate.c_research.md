# Research: sources/llvm-project/openmp/runtime/test/threadprivate/omp_threadprivate.c

## Purpose
This C runtime test belongs to the OpenMP threadprivate storage semantics area. It checks persistence and isolation of threadprivate globals across parallel regions.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_testsuite`, `omp_set_dynamic`, `omp_get_num_threads`, `omp_get_thread_num`. OpenMP clauses/directive keywords exercised: `threadprivate`, `parallel`, `private`, `for`, `reduction`.

## Control Flow
Entry/helper functions observed: `test_omp_threadprivate`, `main`. The test initializes threadprivate state, enters parallel/worksharing regions, and checks that each thread observes its own copy instead of a shared global mutation. Key OpenMP directives encountered: `#pragma omp threadprivate(sum0)`, `#pragma omp threadprivate(myvalue)`, `#pragma omp parallel private(i)`, `#pragma omp for`, `#pragma omp critical`, `#pragma omp parallel`, `#pragma omp master`, `#pragma omp parallel reduction(+:num_failed)`.

## Dependencies
Includes: `#include "omp_testsuite.h"`, `#include <stdlib.h>`, `#include <stdio.h>`.

## Integration Points
Integrates with compiler-emitted threadprivate registration and libomp per-thread storage lookup. Lit execution is described by `%libomp-compile-and-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results.

## Test/Build Signals
Build/run lines: `%libomp-compile-and-run`. Constraints: No explicit `REQUIRES`, `UNSUPPORTED`, or `XFAIL` constraints are declared. Runtime status/output literals were not summarized because source string literals are mostly diagnostic/trace text.
