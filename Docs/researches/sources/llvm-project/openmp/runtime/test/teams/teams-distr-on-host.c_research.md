# Research: sources/llvm-project/openmp/runtime/test/teams/teams-distr-on-host.c

## Purpose
This C runtime test belongs to the OpenMP teams runtime behavior area. It checks `teams distribute` execution on the host path.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_set_num_threads`, `omp_get_thread_num`, `omp_get_team_num`. OpenMP clauses/directive keywords exercised: `parallel`, `reduction`, `target`, `teams`, `distribute`, `private`.

## Control Flow
Entry/helper functions observed: `main`. The test enters a `teams` or `target teams` region, records team/thread participation, and validates the observed counts against requested bounds or expected host execution behavior. Key OpenMP directives encountered: `#pragma omp parallel reduction(+:wrong_counts)`, `#pragma omp target teams distribute map(tofrom: A[:size]) private(i)`, `#pragma omp critical`.

## Dependencies
Includes: `#include <stdio.h>`, `#include <omp.h>`.

## Integration Points
Integrates with libomp teams creation, league sizing, team/thread numbering APIs, and host target fallback where present. Lit execution is described by `%libomp-compile-and-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results.

## Test/Build Signals
Build/run lines: `%libomp-compile-and-run`. Constraints: `UNSUPPORTED: icc, gcc`. Runtime status/output literals include `failed\n`, `passed\n`.
