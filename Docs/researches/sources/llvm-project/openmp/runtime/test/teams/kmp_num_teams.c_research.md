# Research: sources/llvm-project/openmp/runtime/test/teams/kmp_num_teams.c

## Purpose
This C runtime test belongs to the OpenMP teams runtime behavior area. It validates lower/upper team-count bounds and thread-limit handling for `omp teams`.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `kmp_int32`, `omp_get_team_num`, `omp_get_num_teams`, `omp_get_thread_num`, `omp_get_num_threads`, `omp_set_num_threads`. OpenMP clauses/directive keywords exercised: `teams`, `shared`, `parallel`, `atomic`. Important macros: `#define NT 8`.

## Control Flow
Entry/helper functions observed: `check_num_teams`, `main`. The test enters a `teams` or `target teams` region, records team/thread participation, and validates the observed counts against requested bounds or expected host execution behavior. Key OpenMP directives encountered: `#pragma omp teams default(shared)`, `#pragma omp parallel`, `#pragma omp atomic`.

## Dependencies
Includes: `#include <stdio.h>`, `#include <stdlib.h>`, `#include <omp.h>`. Macros/configuration in the file include `#define NT 8`.

## Integration Points
Integrates with libomp teams creation, league sizing, team/thread numbering APIs, and host target fallback where present. Lit execution is described by `%libomp-compile-and-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results.

## Test/Build Signals
Build/run lines: `%libomp-compile-and-run`. Constraints: `UNSUPPORTED: gcc` `UNSUPPORTED: icc-18, icc-19`. Runtime status/output literals include `error: invalid number of teams=%d\n`, `error: invalid number of threads=%d\n`, `error: a (%d) != nteams * nthreads (%d)\n`, `Test Passed\n`.
