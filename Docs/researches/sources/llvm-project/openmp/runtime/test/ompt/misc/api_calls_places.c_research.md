# Research: sources/llvm-project/openmp/runtime/test/ompt/misc/api_calls_places.c

## Purpose
This OMPT test compares OMPT place-query APIs with corresponding OpenMP place APIs. The source comments also state: clang-format off clang-format on

## Important APIs/Data Structures
- Includes/declarations: `callback.h`, `omp.h`, `sched.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `ompt_get_thread_data`, `omp_get_num_places`, `ompt_get_num_places`, `omp_ids_size`, `omp_get_place_num_procs`, `omp_ids`, `omp_get_place_proc_ids`, `ompt_ids_size`, `ompt_get_place_proc_ids`, `ompt_ids`, `omp_get_place_num`, `ompt_get_place_num`, `omp_nums_size`, `omp_get_partition_num_places`, `omp_nums`, `omp_get_partition_place_nums`, `ompt_nums_size`, `ompt_get_partition_place_nums`, `ompt_nums`, `ompt_get_proc_id`, `omp_get_num_procs`, `ompt_get_num_procs`.
- OpenMP directives used: `#pragma omp parallel num_threads(1)`.
- Local helpers, macros, or test entry points: `print_list`, `main`, `__USE_GNU`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `print_list`, `main`. The OpenMP regions/directives that drive the behavior are `#pragma omp parallel num_threads(1)`. Observable behavior is also part of the control flow: printed trace lines are matched by FileCheck patterns embedded in the source comments.

## Dependencies
Header dependencies visible from the source are `callback.h`, `omp.h`, `sched.h`. Lit feature requirements: // REQUIRES: ompt, linux. Important environment/configuration symbols referenced include `RUN`, `OMP_PLACES`, `REQUIRES`, `NULL`, `CHECK`, `NULL_POINTER`, `MASTER_ID`, `SAME`, `NUM_PLACES`, `PROC_IDS`, `PLACE_NUM`, `PARTITION_PLACE_NUMS`, `CPU_ID`, `NUM_PROCS`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It includes the shared OMPT callback tool helper so callback traces are produced uniformly.

## Risks
- Affinity/topology behavior depends on host CPU masks, place availability, and optional hwloc support.
- OMPT and FileCheck-heavy tests are sensitive to callback ordering, return-address formatting, and platform feature gates.

## Test/Build Signals
- RUN: // RUN: %libomp-compile && env OMP_PLACES=cores %libomp-run | FileCheck %s
- REQUIRES: // REQUIRES: ompt, linux
- FileCheck coverage: 17 check-related comment line(s), including `// CHECK: 0: NULL_POINTER=[[NULL:.*$]]`.
