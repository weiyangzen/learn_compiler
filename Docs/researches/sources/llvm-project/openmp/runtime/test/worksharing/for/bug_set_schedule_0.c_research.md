# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/bug_set_schedule_0.c

## Purpose
This C runtime test belongs to the OpenMP worksharing loop scheduling and collapse behavior area. It documents the directives, helpers, and validation signals visible in the file.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_testsuite`, `omp_set_schedule`, `omp_sched_dynamic`. OpenMP clauses/directive keywords exercised: `parallel`, `for`, `schedule`, `atomic`.

## Control Flow
Entry/helper functions observed: `test_set_schedule_0`, `main`. The control path configures an OpenMP worksharing loop, records per-iteration effects or per-thread counts, and returns failure if scheduling, ordering, collapse, or data-sharing semantics differ from expectations. Key OpenMP directives encountered: `#pragma omp parallel`, `#pragma omp for schedule(runtime)`, `#pragma omp atomic`.

## Dependencies
Includes: `#include <stdio.h>`, `#include <omp.h>`, `#include "omp_testsuite.h"`.

## Integration Points
Integrates with libomp loop dispatch, scheduling, ordered/doacross, and collapse handling. Lit execution is described by `%libomp-compile-and-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results.

## Test/Build Signals
Build/run lines: `%libomp-compile-and-run`. Constraints: No explicit `REQUIRES`, `UNSUPPORTED`, or `XFAIL` constraints are declared.
