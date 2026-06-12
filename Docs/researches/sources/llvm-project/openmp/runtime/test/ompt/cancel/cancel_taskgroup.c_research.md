# Research: sources/llvm-project/openmp/runtime/test/ompt/cancel/cancel_taskgroup.c

## Purpose
This OMPT test checks OMPT taskgroup cancellation, task creation/scheduling, and discarded-task reporting. The source comments also state: clang-format off Current GOMP interface implementation does not support cancellation; icc 16 has a bug clang-format on

## Important APIs/Data Structures
- Includes/declarations: `callback.h`, `unistd.h`, `stdio.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `ompt_callback_masked`, `ompt_callback_task_create`, `ompt_callback_task_schedule`, `ompt_callback_cancel`, `ompt_callback_thread_begin`, `ompt_event_masked_begin`, `ompt_event_task_create`, `ompt_task_explicit`, `ompt_task_undeferred`, `ompt_event_task_schedule`, `ompt_task_switch`, `ompt_event_cancel`, `ompt_cancel_taskgroup`, `ompt_cancel_activated`, `ompt_task_cancel`, `ompt_cancel_discarded_task`, `ompt_event_thread_begin`, `ompt_thread_worker`, `ompt_cancel_detected`.
- OpenMP directives used: `#pragma omp parallel num_threads(2)`, `#pragma omp master`, `#pragma omp taskgroup`, `#pragma omp task shared(condition)`, `#pragma omp cancellation point taskgroup`, `#pragma omp task if (0) shared(condition)`, `#pragma omp cancel taskgroup`, `#pragma omp barrier`.
- Local helpers, macros, or test entry points: `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `main`. The OpenMP regions/directives that drive the behavior are `#pragma omp parallel num_threads(2)`, `#pragma omp master`, `#pragma omp taskgroup`, `#pragma omp task shared(condition)`, `#pragma omp cancellation point taskgroup`, `#pragma omp task if (0) shared(condition)`, `#pragma omp cancel taskgroup`, `#pragma omp barrier`. Observable behavior is also part of the control flow: printed trace lines are matched by FileCheck patterns embedded in the source comments.

## Dependencies
Header dependencies visible from the source are `callback.h`, `unistd.h`, `stdio.h`. Lit feature requirements: // REQUIRES: ompt. Unsupported configurations are declared in-source: // UNSUPPORTED: clang-3, clang-4.0.0. Expected-failure markings are declared in-source: // XFAIL: gcc, icc-16. Important environment/configuration symbols referenced include `RUN`, `OMP_CANCELLATION`, `REQUIRES`, `UNSUPPORTED`, `GOMP`, `XFAIL`, `OMPT_SIGNAL`, `OMPT_WAIT`, `CHECK`, `NOT`, `NULL_POINTER`, `NULL`, `MASTER_ID`, `SAME`, `PARALLEL_ID`, `PARENT_TASK_ID`, `FIRST_TASK_ID`, `SECOND_TASK_ID`, `THIRD_TASK_ID`, `CANCEL_TASK_ID`, `DAG`, `THREAD_ID`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It includes the shared OMPT callback tool helper so callback traces are produced uniformly.

## Risks
- OMPT and FileCheck-heavy tests are sensitive to callback ordering, return-address formatting, and platform feature gates.
- Concurrency regressions may appear as rare hangs, lost updates, or nondeterministic traces rather than simple compile failures.

## Test/Build Signals
- RUN: // RUN:  %libomp-compile && env OMP_CANCELLATION=true %libomp-run | %sort-threads | FileCheck %s
- REQUIRES: // REQUIRES: ompt
- UNSUPPORTED: // UNSUPPORTED: clang-3, clang-4.0.0
- XFAIL: // XFAIL: gcc, icc-16
- FileCheck coverage: 21 check-related comment line(s), including `// CHECK-NOT: {{^}}0: Could not register callback 'ompt_callback_masked'`.
