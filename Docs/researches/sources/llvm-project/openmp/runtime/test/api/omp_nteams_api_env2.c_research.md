# Research: sources/llvm-project/openmp/runtime/test/api/omp_nteams_api_env2.c

## Purpose
This OpenMP runtime API test checks API setters override or coexist with environment-provided teams defaults.

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `stdlib.h`, `omp.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_set_num_teams`, `omp_get_max_teams`, `omp_set_teams_thread_limit`, `omp_get_teams_thread_limit`.
- OpenMP directives used: none.
- Local helpers, macros, or test entry points: `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `main`.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `stdlib.h`, `omp.h`. Important environment/configuration symbols referenced include `RUN`, `OMP_NUM_TEAMS`, `OMP_TEAMS_THREAD_LIMIT`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source.

## Risks
- The main risk is drift between OpenMP specification expectations, compiler support, and the libomp lit harness substitutions.

## Test/Build Signals
- RUN: // RUN: %libomp-compile && env OMP_NUM_TEAMS=5 OMP_TEAMS_THREAD_LIMIT=7 %libomp-run
