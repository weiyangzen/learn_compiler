# Research: sources/llvm-project/openmp/runtime/test/ompt/misc/api_calls_without_ompt.c

## Purpose
This OMPT test checks OMPT inquiry entry points when OMPT is present but not actively enabled by a tool. The source comments also state: clang-format off clang-format on Call OpenMP API function to force initialization of OMPT. (omp_get_thread_num() does not work because it just returns 0 if the

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `inttypes.h`, `omp.h`, `omp-tools.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `ompt_set_callback_t`, `ompt_set_callback`, `ompt_get_callback_t`, `ompt_get_callback`, `ompt_get_state_t`, `ompt_get_state`, `ompt_get_task_info_t`, `ompt_get_task_info`, `ompt_get_thread_data_t`, `ompt_get_thread_data`, `ompt_get_parallel_info_t`, `ompt_get_parallel_info`, `ompt_get_unique_id_t`, `ompt_get_unique_id`, `ompt_get_num_procs_t`, `ompt_get_num_procs`, `ompt_get_num_places_t`, `ompt_get_num_places`, `ompt_get_place_proc_ids_t`, `ompt_get_place_proc_ids`, `ompt_get_place_num_t`, `ompt_get_place_num`, `ompt_get_partition_place_nums_t`, `ompt_get_partition_place_nums`, `ompt_get_proc_id_t`, `ompt_get_proc_id`, `ompt_enumerate_states_t`, `ompt_enumerate_states`, `ompt_enumerate_mutex_impls_t`, `ompt_enumerate_mutex_impls`, `omp_get_thread_num`, `omp_get_num_threads`.
- OpenMP directives used: none.
- Local helpers, macros, or test entry points: `main`, `ompt_initialize`, `ompt_finalize`, `_BSD_SOURCE`, `_DEFAULT_SOURCE`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `main`, `ompt_initialize`, `ompt_finalize`. Observable behavior is also part of the control flow: printed trace lines are matched by FileCheck patterns embedded in the source comments. For OMPT cases, runtime startup calls `ompt_start_tool`/`ompt_initialize`, registers callbacks, then the OpenMP workload causes callback output before finalization.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `inttypes.h`, `omp.h`, `omp-tools.h`. Lit feature requirements: // REQUIRES: ompt. Important environment/configuration symbols referenced include `RUN`, `REQUIRES`, `API`, `OMPT`, `NULL`, `CHECK`, `NULL_POINTER`, `MASTER_ID`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source.

## Risks
- OMPT and FileCheck-heavy tests are sensitive to callback ordering, return-address formatting, and platform feature gates.

## Test/Build Signals
- RUN: // RUN: %libomp-compile-and-run | FileCheck %s
- REQUIRES: // REQUIRES: ompt
- FileCheck coverage: 14 check-related comment line(s), including `// CHECK: 0: NULL_POINTER=[[NULL:.*$]]`.
