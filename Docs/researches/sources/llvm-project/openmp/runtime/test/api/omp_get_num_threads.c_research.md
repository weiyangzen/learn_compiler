# Research: sources/llvm-project/openmp/runtime/test/api/omp_get_num_threads.c

## Purpose
This OpenMP runtime API test checks reported team size inside and outside a parallel region.

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `omp_testsuite.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_testsuite`, `omp_get_num_threads`.
- OpenMP directives used: `
  #pragma omp parallel`, `    #pragma omp critical`, `    #pragma omp single`.
- Local helpers, macros, or test entry points: `test_omp_get_num_threads`, `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `test_omp_get_num_threads`, `main`. The OpenMP regions/directives that drive the behavior are `
  #pragma omp parallel`, `    #pragma omp critical`, `    #pragma omp single`.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `omp_testsuite.h`. Important environment/configuration symbols referenced include `RUN`, `REPETITIONS`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It uses the classic `omp_testsuite.h` helpers for result reporting and repeated test execution.

## Risks
- Concurrency regressions may appear as rare hangs, lost updates, or nondeterministic traces rather than simple compile failures.

## Test/Build Signals
- RUN: // RUN: %libomp-compile-and-run
