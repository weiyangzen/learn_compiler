# Research: sources/llvm-project/openmp/runtime/test/env/kmp_set_dispatch_buf.c

## Purpose
This environment test stress-tests configurable dispatch-buffer counts with dynamic or guided schedules. The source comments also state: run many small dynamic loops to stress the dispatch buffer system

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `omp.h`, `stdlib.h`, `limits.h`, `omp_testsuite.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_testsuite`.
- OpenMP directives used: `  #pragma omp parallel`, `      #pragma omp for schedule(MY_SCHEDULE) nowait`, `        #pragma omp atomic`.
- Local helpers, macros, or test entry points: `test_kmp_set_disp_num_buffers`, `main`, `INCR`, `MY_MAX`, `MY_MIN`, `NUM_LOOPS`, `MY_SCHEDULE`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `test_kmp_set_disp_num_buffers`, `main`. The OpenMP regions/directives that drive the behavior are `  #pragma omp parallel`, `      #pragma omp for schedule(MY_SCHEDULE) nowait`, `        #pragma omp atomic`.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `omp.h`, `stdlib.h`, `limits.h`, `omp_testsuite.h`. Unsupported configurations are declared in-source: // UNSUPPORTED: clang-11, clang-12. Important environment/configuration symbols referenced include `RUN`, `KMP_DISP_NUM_BUFFERS`, `DMY_SCHEDULE`, `UNSUPPORTED`, `INCR`, `MY_MAX`, `MY_MIN`, `NUM_LOOPS`, `MY_SCHEDULE`, `REPETITIONS`.

## Integration Points
The file integrates with LLVM lit through 11 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It uses the classic `omp_testsuite.h` helpers for result reporting and repeated test execution.

## Risks
- Environment parsing is part of the test surface, so changes in diagnostics or default ICV precedence can affect results.
- Direct libomp ABI or KMP extension usage can break when internal entry-point signatures or extension semantics change.
- Concurrency regressions may appear as rare hangs, lost updates, or nondeterministic traces rather than simple compile failures.

## Test/Build Signals
- RUN: // RUN: %libomp-compile; // RUN: env KMP_DISP_NUM_BUFFERS=0 %libomp-run; // RUN: env KMP_DISP_NUM_BUFFERS=1 %libomp-run; // RUN: env KMP_DISP_NUM_BUFFERS=3 %libomp-run; // RUN: env KMP_DISP_NUM_BUFFERS=4 %libomp-run; // RUN: env KMP_DISP_NUM_BUFFERS=7 %libomp-run; // RUN: %libomp-compile -DMY_SCHEDULE=guided; // RUN: env KMP_DISP_NUM_BUFFERS=1 %libomp-run; ... plus 3 more
- UNSUPPORTED: // UNSUPPORTED: clang-11, clang-12
