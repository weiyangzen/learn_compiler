# Research: sources/llvm-project/openmp/runtime/test/threadprivate/omp_threadprivate_for.c

## Purpose
This C runtime test belongs to the OpenMP threadprivate storage semantics area. It checks that a threadprivate loop induction/storage variable remains per-thread across a parallel for.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_testsuite`. OpenMP clauses/directive keywords exercised: `threadprivate`, `parallel`, `for`.

## Control Flow
Entry/helper functions observed: `test_omp_threadprivate_for`, `main`. The test initializes threadprivate state, enters parallel/worksharing regions, and checks that each thread observes its own copy instead of a shared global mutation. Key OpenMP directives encountered: `#pragma omp threadprivate(i)`, `#pragma omp parallel`, `#pragma omp for`, `#pragma omp critical`.

## Dependencies
Includes: `#include "omp_testsuite.h"`, `#include <stdlib.h>`, `#include <stdio.h>`.

## Integration Points
Integrates with compiler-emitted threadprivate registration and libomp per-thread storage lookup. Lit execution is described by `%libomp-compile-and-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results.

## Test/Build Signals
Build/run lines: `%libomp-compile-and-run`. Constraints: No explicit `REQUIRES`, `UNSUPPORTED`, or `XFAIL` constraints are declared.
