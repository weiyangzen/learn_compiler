# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/kmp_doacross_check.c

## Purpose
This C runtime test belongs to the OpenMP worksharing loop scheduling and collapse behavior area. It validates ordered doacross dependency behavior in worksharing loops.

## Important APIs/Data Structures
OpenMP clauses/directive keywords exercised: `parallel`, `for`, `nowait`, `schedule`. C++/C aggregate types/classes: `dim`. Important macros: `#define N   1000`.

## Control Flow
Entry/helper functions observed: `main`. The control path configures an OpenMP worksharing loop, records per-iteration effects or per-thread counts, and returns failure if scheduling, ordering, collapse, or data-sharing semantics differ from expectations. Key OpenMP directives encountered: `#pragma omp parallel num_threads(4)`, `#pragma omp for nowait schedule(dynamic)`.

## Dependencies
Includes: `#include <stdio.h>`. Macros/configuration in the file include `#define N   1000`.

## Integration Points
Integrates with libomp loop dispatch, scheduling, ordered/doacross, and collapse handling. Lit execution is described by `%libomp-compile-and-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results.

## Test/Build Signals
Build/run lines: `%libomp-compile-and-run`. Constraints: `UNSUPPORTED: gcc`. Runtime status/output literals include `passed\n`, `failed %d != %d\n`.
