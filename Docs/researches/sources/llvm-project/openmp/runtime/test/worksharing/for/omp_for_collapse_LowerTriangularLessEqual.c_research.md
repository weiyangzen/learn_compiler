# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/omp_for_collapse_LowerTriangularLessEqual.c

## Purpose
This C runtime test belongs to the OpenMP worksharing loop scheduling and collapse behavior area. It validates collapsed worksharing loop execution, including rectangular and non-rectangular iteration spaces.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_get_max_threads`, `omp_set_num_threads`, `omp_get_thread_num`. OpenMP clauses/directive keywords exercised: `parallel`, `shared`, `for`, `schedule`, `collapse`. Important macros: `#define MAX_BOUND 64`, `#define NO_EFFICIENCY_CHECK`.

## Control Flow
Entry/helper functions observed: `ZeroOut`, `Free`, `test`, `main`. The control path configures an OpenMP worksharing loop, records per-iteration effects or per-thread counts, and returns failure if scheduling, ordering, collapse, or data-sharing semantics differ from expectations. Key OpenMP directives encountered: `#pragma omp parallel shared(iterations_per_thread, execution_count)`, `#pragma omp for schedule(static) collapse(2)`.

## Dependencies
Includes: `#include <stdio.h>`, `#include <stdlib.h>`, `#include <string.h>`, `#include "omp.h"`. Macros/configuration in the file include `#define MAX_BOUND 64`, `#define NO_EFFICIENCY_CHECK`.

## Integration Points
Integrates with libomp loop dispatch, scheduling, ordered/doacross, and collapse handling. Lit execution is described by `%libomp-compile-and-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results. Boundary arithmetic is central to this test; signed overflow, off-by-one canonicalization, and rectangularization mistakes are high-risk areas.

## Test/Build Signals
Build/run lines: `%libomp-compile-and-run`. Constraints: `XFAIL: msvc`. Runtime status/output literals include `ERROR: valid iteration [%i,%i] executed %i times.\n`, `ERROR: invalid iteration [%i,%i] executed %i times.\n`, `ERROR: Inefficient Collapse thread %d of %d assigned %i`, `PASSED\r\n`.
