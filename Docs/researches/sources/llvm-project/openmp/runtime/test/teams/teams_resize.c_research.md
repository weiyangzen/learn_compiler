# Research: sources/llvm-project/openmp/runtime/test/teams/teams_resize.c

## Purpose
This C runtime test belongs to the OpenMP teams runtime behavior area. It stresses target teams sizing when dynamic thread adjustment is enabled.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_get_max_threads`, `omp_get_num_threads`, `omp_get_num_teams`, `omp_get_team_num`, `omp_get_thread_num`. OpenMP clauses/directive keywords exercised: `target`, `teams`, `parallel`. Important macros: `#define NUM_TIMES 10`.

## Control Flow
Entry/helper functions observed: `main`. The test enters a `teams` or `target teams` region, records team/thread participation, and validates the observed counts against requested bounds or expected host execution behavior. Key OpenMP directives encountered: `#pragma omp target teams num_teams(num_teams) thread_limit(thread_limit)`, `#pragma omp parallel num_threads(thread_limit)`.

## Dependencies
Includes: `#include <stdio.h>`, `#include <stdlib.h>`, `#include <omp.h>`. Macros/configuration in the file include `#define NUM_TIMES 10`. Run-time environment variables from lit commands: `OMP_DYNAMIC`, `KMP_DYNAMIC_MODE`.

## Integration Points
Integrates with libomp teams creation, league sizing, team/thread numbering APIs, and host target fallback where present. Lit execution is described by `%libomp-compile && env OMP_DYNAMIC=true KMP_DYNAMIC_MODE=random %libomp-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results.

## Test/Build Signals
Build/run lines: `%libomp-compile && env OMP_DYNAMIC=true KMP_DYNAMIC_MODE=random %libomp-run`. Constraints: `UNSUPPORTED: icc, gcc`. Runtime status/output literals include `error: my_num_teams (%d) invalid\n`, `error: my_team_id (%d) invalid (nteams = %d)\n`, `error: my_thread_id (%d) invalid (my_num_threads = %d)\n`.
