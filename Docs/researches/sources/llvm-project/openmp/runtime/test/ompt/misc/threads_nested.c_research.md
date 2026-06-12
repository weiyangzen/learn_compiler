# Research: sources/llvm-project/openmp/runtime/test/ompt/misc/threads_nested.c

## Purpose
This OMPT test checks OMPT thread begin/end behavior with nested parallelism enabled. The source comments also state: clang-format off clang-format on clang-format off

## Important APIs/Data Structures
- Includes/declarations: `callback.h`, `omp.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_set_nested`, `ompt_event_thread_begin`, `ompt_thread_initial`, `ompt_event_thread_end`, `ompt_thread_worker`.
- OpenMP directives used: `#pragma omp parallel num_threads(2)`.
- Local helpers, macros, or test entry points: `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `main`. The OpenMP regions/directives that drive the behavior are `#pragma omp parallel num_threads(2)`. Observable behavior is also part of the control flow: printed trace lines are matched by FileCheck patterns embedded in the source comments.

## Dependencies
Header dependencies visible from the source are `callback.h`, `omp.h`. Lit feature requirements: // REQUIRES: ompt. Important environment/configuration symbols referenced include `RUN`, `REQUIRES`, `OMPT_SIGNAL`, `OMPT_WAIT`, `CHECK`, `NULL_POINTER`, `NULL`, `MASTER_ID`, `SAME`, `WORKER_ID1`, `WORKER_ID2`, `WORKER_ID3`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It includes the shared OMPT callback tool helper so callback traces are produced uniformly.

## Risks
- OMPT and FileCheck-heavy tests are sensitive to callback ordering, return-address formatting, and platform feature gates.

## Test/Build Signals
- RUN: // RUN: %libomp-compile-and-run | %sort-threads | FileCheck %s
- REQUIRES: // REQUIRES: ompt
- FileCheck coverage: 17 check-related comment line(s), including `// CHECK: 0: NULL_POINTER=[[NULL:.*$]]`.
