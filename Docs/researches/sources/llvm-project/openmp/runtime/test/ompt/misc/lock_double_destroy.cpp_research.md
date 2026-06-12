# Research: sources/llvm-project/openmp/runtime/test/ompt/misc/lock_double_destroy.cpp

## Purpose
This OMPT test documents an OMPT lock-destroy edge case that is currently gated as needing a fix. The source comments also state: clang-format off disabled until fixed, see: https://github.com/llvm/llvm-project/pull/145625#issuecomment-3007625680 remove "needs-fix", after fixing the issue in the runtime clang-format on

## Important APIs/Data Structures
- Includes/declarations: `callback.h`, `omp_testsuite.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_testsuite`, `ompt_finalize_tool`, `omp_lock_t`, `omp_init_lock`, `omp_destroy_lock`, `ompt_event_thread_begin`, `ompt_thread_initial`, `ompt_event_init_lock`, `ompt_event_parallel_begin`, `ompt_event_parallel_end`, `ompt_event_thread_end`, `ompt_event_runtime_shutdown`.
- OpenMP directives used: none.
- Local helpers, macros, or test entry points: `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `main`. Observable behavior is also part of the control flow: printed trace lines are matched by FileCheck patterns embedded in the source comments.

## Dependencies
Header dependencies visible from the source are `callback.h`, `omp_testsuite.h`. Lit feature requirements: // REQUIRES: ompt, needs-fix. Important environment/configuration symbols referenced include `RUN`, `REQUIRES`, `CHECK`, `NULL_POINTER`, `NULL`, `THREAD_ID`, `SAME`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It uses the classic `omp_testsuite.h` helpers for result reporting and repeated test execution. It includes the shared OMPT callback tool helper so callback traces are produced uniformly.

## Risks
- OMPT and FileCheck-heavy tests are sensitive to callback ordering, return-address formatting, and platform feature gates.
- Concurrency regressions may appear as rare hangs, lost updates, or nondeterministic traces rather than simple compile failures.

## Test/Build Signals
- RUN: // RUN: %libomp-cxx-compile-and-run | FileCheck %s
- REQUIRES: // REQUIRES: ompt, needs-fix
- FileCheck coverage: 10 check-related comment line(s), including `// CHECK: 0: NULL_POINTER=[[NULL:.*$]]`.
