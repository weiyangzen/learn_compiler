# Research: sources/llvm-project/openmp/runtime/test/ompt/parallel/dynamic_not_enough_threads.c

## Purpose
This OMPT test checks OMPT parallel callbacks when `OMP_THREAD_LIMIT` constrains the requested dynamic team. The source comments also state: clang-format off clang-format on clang-format off Check if libomp supports the callbacks for this test.

## Important APIs/Data Structures
- Includes/declarations: `callback.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_set_dynamic`, `ompt_callback_thread_begin`, `ompt_callback_thread_end`, `ompt_callback_parallel_begin`, `ompt_callback_parallel_end`, `ompt_callback_implicit_task`, `ompt_event_parallel_begin`, `ompt_event_implicit_task_begin`, `ompt_event_implicit_task_end`, `ompt_event_parallel_end`.
- OpenMP directives used: `
#pragma omp parallel num_threads(4)`.
- Local helpers, macros, or test entry points: `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `main`. The OpenMP regions/directives that drive the behavior are `
#pragma omp parallel num_threads(4)`. Observable behavior is also part of the control flow: printed trace lines are matched by FileCheck patterns embedded in the source comments.

## Dependencies
Header dependencies visible from the source are `callback.h`. Lit feature requirements: // REQUIRES: ompt. Important environment/configuration symbols referenced include `RUN`, `OMP_THREAD_LIMIT`, `REQUIRES`, `CHECK`, `NOT`, `NULL_POINTER`, `NULL`, `MASTER_ID`, `PARENT_TASK_ID`, `PARALLEL_ID`, `RETURN_ADDRESS`, `PARALLEL_INVOKER`, `IMPLICIT_TASK_ID`, `IMPLICIT_PARALLEL_ID`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It includes the shared OMPT callback tool helper so callback traces are produced uniformly.

## Risks
- Environment parsing is part of the test surface, so changes in diagnostics or default ICV precedence can affect results.
- OMPT and FileCheck-heavy tests are sensitive to callback ordering, return-address formatting, and platform feature gates.

## Test/Build Signals
- RUN: // RUN: %libomp-compile && env OMP_THREAD_LIMIT=2 %libomp-run | FileCheck %s
- REQUIRES: // REQUIRES: ompt
- FileCheck coverage: 16 check-related comment line(s), including `// CHECK-NOT: {{^}}0: Could not register callback 'ompt_callback_thread_begin'`.
