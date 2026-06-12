# Research: sources/llvm-project/openmp/runtime/test/ompt/misc/api_calls_from_other_thread.cpp

## Purpose
This OMPT test checks OMPT inquiry routines when called from a non-OpenMP-created thread. The source comments also state: clang-format off clang-format on

## Important APIs/Data Structures
- Includes/declarations: `thread`, `callback.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `ompt_data_t`, `ompt_get_thread_data`, `ompt_get_num_places`, `ompt_get_place_proc_ids`, `ompt_get_place_num`, `ompt_get_partition_place_nums`, `ompt_get_proc_id`, `ompt_get_num_procs`, `ompt_callback_t`, `ompt_get_callback`, `ompt_callback_thread_begin`, `ompt_get_state`, `ompt_state_undefined`, `ompt_enumerate_states`, `ompt_mutex_impl_none`, `ompt_enumerate_mutex_impls`, `ompt_get_parallel_info`, `ompt_get_task_info`.
- OpenMP directives used: `#pragma omp parallel num_threads(1)`.
- Local helpers, macros, or test entry points: `f`, `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `f`, `main`. The OpenMP regions/directives that drive the behavior are `#pragma omp parallel num_threads(1)`. Observable behavior is also part of the control flow: printed trace lines are matched by FileCheck patterns embedded in the source comments.

## Dependencies
Header dependencies visible from the source are `thread`, `callback.h`. Lit feature requirements: // REQUIRES: ompt, linux. Important environment/configuration symbols referenced include `RUN`, `REQUIRES`, `NULL`, `CHECK`, `NULL_POINTER`, `MASTER_ID`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It includes the shared OMPT callback tool helper so callback traces are produced uniformly.

## Risks
- OMPT and FileCheck-heavy tests are sensitive to callback ordering, return-address formatting, and platform feature gates.

## Test/Build Signals
- RUN: // RUN: %libomp-cxx-compile-and-run | FileCheck %s
- REQUIRES: // REQUIRES: ompt, linux
- FileCheck coverage: 14 check-related comment line(s), including `// CHECK: 0: NULL_POINTER=[[NULL:.*$]]`.
