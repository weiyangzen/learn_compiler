# Research: sources/llvm-project/openmp/runtime/test/tasking/task_teams_stress_test.cpp

## Purpose
This C++ runtime test belongs to the OpenMP tasking runtime behavior area. It validates stress coverage for tasks, nested parallel regions, barriers, and team splitting.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_event_handle_t`, `omp_fulfill_event`, `omp_get_thread_num`, `omp_set_max_active_levels`. OpenMP clauses/directive keywords exercised: `atomic`, `firstprivate`, `target`, `nowait`, `parallel`, `shared`. Important macros: `#define NTIMES 5`.

## Control Flow
Entry/helper functions observed: `task_inc_a`, `task_inc_split_a`, `task_inc_a_hidden_helper`, `task_inc_a_detached`, `check_a`, `test_tasks`, `test_base`, `test_nest`; plus 9 more. The main path creates a controlled OpenMP region, spawns tasks or taskloops with the listed clauses, then checks final counters/prints after synchronization such as `taskwait`, taskgroup exit, barriers, or implicit region joins. Key OpenMP directives encountered: `#pragma omp task`, `#pragma omp atomic`, `#pragma omp task firstprivate(low, high)`, `#pragma omp target map(tofrom : a[0]) nowait`, `#pragma omp task detach(handle)`, `#pragma omp barrier`, `#pragma omp master`, `#pragma omp parallel num_threads(nthreads) shared(a)`; plus 2 more.

## Dependencies
Includes: `#include <assert.h>`, `#include <stdio.h>`, `#include <stdlib.h>`, `#include <omp.h>`. Macros/configuration in the file include `#define NTIMES 5`. Run-time environment variables from lit commands: `KMP_HOT_TEAMS_MAX_LEVEL`, `KMP_HOT_TEAMS_MODE`, `DUSE_HIDDEN_HELPERS`.

## Integration Points
Integrates with libomp task scheduling, task data environment setup, and synchronization code paths. Lit execution is described by `%libomp-cxx-compile` `env KMP_HOT_TEAMS_MAX_LEVEL=0 %libomp-run` `env KMP_HOT_TEAMS_MAX_LEVEL=1 KMP_HOT_TEAMS_MODE=0 %libomp-run` `env KMP_HOT_TEAMS_MAX_LEVEL=1 KMP_HOT_TEAMS_MODE=1 %libomp-run` and 12 more run lines.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results.

## Test/Build Signals
Build/run lines: `%libomp-cxx-compile` `env KMP_HOT_TEAMS_MAX_LEVEL=0 %libomp-run` `env KMP_HOT_TEAMS_MAX_LEVEL=1 KMP_HOT_TEAMS_MODE=0 %libomp-run` `env KMP_HOT_TEAMS_MAX_LEVEL=1 KMP_HOT_TEAMS_MODE=1 %libomp-run` and 12 more run lines. Constraints: No explicit `REQUIRES`, `UNSUPPORTED`, or `XFAIL` constraints are declared. Runtime status/output literals were not summarized because source string literals are mostly diagnostic/trace text.
