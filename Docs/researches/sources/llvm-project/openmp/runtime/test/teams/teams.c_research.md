# Research: sources/llvm-project/openmp/runtime/test/teams/teams.c

## Purpose
This C runtime test belongs to the OpenMP teams runtime behavior area. It checks basic `teams` and nested `parallel` team/thread accounting.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_get_num_teams`, `omp_get_thread_num`, `omp_get_team_num`, `omp_get_num_threads`. OpenMP clauses/directive keywords exercised: `teams`, `parallel`, `private`. Important macros: `#define NUM_TEAMS 2`, `#define NUM_THREADS_PER_TEAM 3`.

## Control Flow
Entry/helper functions observed: `main`. The test enters a `teams` or `target teams` region, records team/thread participation, and validates the observed counts against requested bounds or expected host execution behavior. Key OpenMP directives encountered: `#pragma omp teams num_teams(NUM_TEAMS)`, `#pragma omp parallel num_threads(NUM_THREADS_PER_TEAM) private(i)`, `#pragma omp barrier`, `#pragma omp single`.

## Dependencies
Includes: `#include <stdio.h>`, `#include <stdlib.h>`, `#include <omp.h>`. Macros/configuration in the file include `#define NUM_TEAMS 2`, `#define NUM_THREADS_PER_TEAM 3`.

## Integration Points
Integrates with libomp teams creation, league sizing, team/thread numbering APIs, and host target fallback where present. Lit execution is described by `%libomp-compile-and-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results.

## Test/Build Signals
Build/run lines: `%libomp-compile-and-run`. Constraints: `UNSUPPORTED: gcc-4, gcc-5, gcc-6, gcc-7, gcc-8` `UNSUPPORTED: icc, clang`. Runtime status/output literals include `error: too many teams: %d\n`, `error: detected number of threads (%d) is not %d\n`, `error: thread id is out of range: %d\n`, `error: team id is out of range: %d\n`, `error: worker %d not flagged\n`.
