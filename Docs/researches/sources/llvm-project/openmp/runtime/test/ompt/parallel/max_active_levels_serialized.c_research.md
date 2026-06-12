# Research: sources/llvm-project/openmp/runtime/test/ompt/parallel/max_active_levels_serialized.c

## Purpose
This OMPT test checks OMPT callbacks for serialized nested regions after limiting active levels. The source comments also state: clang-format off clang-format on clang-format off Check if libomp supports the callbacks for this test.

## Important APIs/Data Structures
- Includes/declarations: `callback.h`, `omp.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_set_nested`, `omp_set_max_active_levels`, `ompt_callback_parallel_begin`, `ompt_callback_parallel_end`, `ompt_callback_implicit_task`, `ompt_callback_mutex_acquire`, `ompt_callback_mutex_acquired`, `ompt_callback_mutex_released`, `ompt_event_parallel_begin`, `ompt_event_implicit_task_begin`, `ompt_event_implicit_task_end`, `ompt_event_parallel_end`.
- OpenMP directives used: `
#pragma omp parallel num_threads(2)`, `#pragma omp parallel num_threads(2)`.
- Local helpers, macros, or test entry points: `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `main`. The OpenMP regions/directives that drive the behavior are `
#pragma omp parallel num_threads(2)`, `#pragma omp parallel num_threads(2)`. Observable behavior is also part of the control flow: printed trace lines are matched by FileCheck patterns embedded in the source comments.

## Dependencies
Header dependencies visible from the source are `callback.h`, `omp.h`. Lit feature requirements: // REQUIRES: ompt. Unsupported configurations are declared in-source: // UNSUPPORTED: gcc-4, gcc-5, gcc-6, gcc-7. Important environment/configuration symbols referenced include `RUN`, `THREADS`, `REQUIRES`, `UNSUPPORTED`, `CHECK`, `NOT`, `NULL_POINTER`, `NULL`, `MASTER_ID`, `PARENT_TASK_ID`, `PARALLEL_ID`, `RETURN_ADDRESS`, `PARALLEL_INVOKER`, `IMPLICIT_TASK_ID`, `IMPLICIT_PARALLEL_ID`, `NESTED_PARALLEL_ID`, `NESTED_RETURN_ADDRESS`, `NESTED_IMPLICIT_TASK_ID`, `THREAD_ID`.

## Integration Points
The file integrates with LLVM lit through 2 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It includes the shared OMPT callback tool helper so callback traces are produced uniformly.

## Risks
- OMPT and FileCheck-heavy tests are sensitive to callback ordering, return-address formatting, and platform feature gates.

## Test/Build Signals
- RUN: // RUN: %libomp-compile-and-run | FileCheck %s; // RUN: %libomp-compile-and-run | %sort-threads | FileCheck --check-prefix=THREADS %s
- REQUIRES: // REQUIRES: ompt
- UNSUPPORTED: // UNSUPPORTED: gcc-4, gcc-5, gcc-6, gcc-7
- FileCheck coverage: 9 check-related comment line(s), including `// CHECK-NOT: {{^}}0: Could not register callback 'ompt_callback_parallel_begin'`.
