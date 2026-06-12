# Research: sources/llvm-project/openmp/runtime/test/affinity/teams-affinity.c

## Purpose
Checks OpenMP teams affinity partitioning against OpenMP place topology across spread, close, and primary team binding modes.

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `stdlib.h`, `string.h`, `libomp_test_affinity.h`, `libomp_test_topology.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_proc_bind_t`, `omp_proc_bind_spread`, `omp_proc_bind_close`, `omp_proc_bind_master`, `omp_get_team_num`.
- OpenMP directives used: `      #pragma omp teams num_teams(nteams)`.
- Local helpers, macros, or test entry points: `set_default_max_nteams`, `get_max_nteams`, `main`, `_GNU_SOURCE`, `_STR`, `STR`, `MAX_NTEAMS`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `set_default_max_nteams`, `get_max_nteams`, `main`. The OpenMP regions/directives that drive the behavior are `      #pragma omp teams num_teams(nteams)`.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `stdlib.h`, `string.h`, `libomp_test_affinity.h`, `libomp_test_topology.h`. Lit feature requirements: // REQUIRES: linux. Unsupported configurations are declared in-source: // UNSUPPORTED: clang-5, clang-6, clang-7, clang-8, clang-9, clang-10; // UNSUPPORTED: gcc-5, gcc-6, gcc-7, gcc-8; // UNSUPPORTED: icc. Important environment/configuration symbols referenced include `RUN`, `OMP_PLACES`, `OMP_TEAMS_THREAD_LIMIT`, `KMP_TEAMS_THREAD_LIMIT`, `KMP_HOT_TEAMS_MAX_LEVEL`, `KMP_TEAMS_PROC_BIND`, `REQUIRES`, `UNSUPPORTED`, `STR`, `MAX_NTEAMS`, `EXIT_FAILURE`, `NULL`, `EXIT_SUCCESS`.

## Integration Points
The file integrates with LLVM lit through 6 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It relies on libomp affinity/topology test helpers for masks, places, and partition checks.

## Risks
- Affinity/topology behavior depends on host CPU masks, place availability, and optional hwloc support.
- Direct libomp ABI or KMP extension usage can break when internal entry-point signatures or extension semantics change.

## Test/Build Signals
- RUN: // RUN: %libomp-compile && env OMP_PLACES=cores OMP_TEAMS_THREAD_LIMIT=1 KMP_TEAMS_THREAD_LIMIT=256 %libomp-run; // RUN: %libomp-compile && env OMP_PLACES=cores OMP_TEAMS_THREAD_LIMIT=1 KMP_TEAMS_THREAD_LIMIT=256 KMP_HOT_TEAMS_MAX_LEVEL=2 %libomp-run; // RUN: %libomp-compile && env OMP_PLACES=cores OMP_TEAMS_THREAD_LIMIT=1 KMP_TEAMS_THREAD_LIMIT=256 KMP_TEAMS_PROC_BIND=close %libomp-run; // RUN: %libomp-compile && env OMP_PLACES=cores OMP_TEAMS_THREAD_LIMIT=1 KMP_TEAMS_THREAD_LIMIT=256 KMP_TEAMS_PROC_BIND=close KMP_HOT_TEAMS_MAX_LEVEL=2 %libomp-run; // RUN: %libomp-compile && env OMP_PLACES=cores OMP_TEAMS_THREAD_LIMIT=1 KMP_TEAMS_THREAD_LIMIT=256 KMP_TEAMS_PROC_BIND=primary %libomp-run; // RUN: %libomp-compile && env OMP_PLACES=cores OMP_TEAMS_THREAD_LIMIT=1 KMP_TEAMS_THREAD_LIMIT=256 KMP_TEAMS_PROC_BIND=primary KMP_HOT_TEAMS_MAX_LEVEL=2 %libomp-run
- REQUIRES: // REQUIRES: linux
- UNSUPPORTED: // UNSUPPORTED: clang-5, clang-6, clang-7, clang-8, clang-9, clang-10; // UNSUPPORTED: gcc-5, gcc-6, gcc-7, gcc-8; // UNSUPPORTED: icc
