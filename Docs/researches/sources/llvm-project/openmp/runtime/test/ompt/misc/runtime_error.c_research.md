# Research: sources/llvm-project/openmp/runtime/test/ompt/misc/runtime_error.c

## Purpose
This OMPT test checks OMPT runtime-error callback delivery through a direct libomp warning call. The source comments also state: clang-format off clang-format on TODO: use error directive when compiler suppors clang-format off

## Important APIs/Data Structures
- Includes/declarations: `string.h`, `stdio.h`, `callback.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `__kmpc_error`, `omp_get_thread_num`, `ompt_warning`, `ompt_event_implicit_task_begin`, `ompt_event_runtime_error`.
- OpenMP directives used: `#pragma omp parallel num_threads(2)`.
- Local helpers, macros, or test entry points: `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `main`. The OpenMP regions/directives that drive the behavior are `#pragma omp parallel num_threads(2)`. Observable behavior is also part of the control flow: printed trace lines are matched by FileCheck patterns embedded in the source comments.

## Dependencies
Header dependencies visible from the source are `string.h`, `stdio.h`, `callback.h`. Lit feature requirements: // REQUIRES: ompt. Important environment/configuration symbols referenced include `RUN`, `REQUIRES`, `TODO`, `NULL`, `CHECK`, `LENGTH`, `NULL_POINTER`, `PRIMARY_ID`, `SAME`, `OMP`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It includes the shared OMPT callback tool helper so callback traces are produced uniformly.

## Risks
- OMPT and FileCheck-heavy tests are sensitive to callback ordering, return-address formatting, and platform feature gates.
- Direct libomp ABI or KMP extension usage can break when internal entry-point signatures or extension semantics change.

## Test/Build Signals
- RUN: // RUN: %libomp-compile-and-run 2>&1 | sort | FileCheck %s
- REQUIRES: // REQUIRES: ompt
- FileCheck coverage: 9 check-related comment line(s), including `// CHECK: {{^}}0: Message length=[[LENGTH:[0-9]+]]`.
