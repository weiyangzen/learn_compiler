# Research: sources/llvm-project/openmp/runtime/test/omp_testsuite.h

## Purpose
Defines shared assertion, reporting, and helper routines used by classic OpenMP runtime API tests.

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `stdlib.h`, `omp.h`, `windows.h`, `pthread.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: none extracted by name.
- OpenMP directives used: `  #pragma omp parallel`, `    #pragma omp atomic`, `  #pragma omp parallel num_threads(nthreads)`, `  #pragma omp parallel proc_bind(spread)`, `  #pragma omp parallel proc_bind(close)`, `  #pragma omp parallel proc_bind(master)`.
- Local helpers, macros, or test entry points: `go_parallel`, `go_parallel_nthreads`, `go_parallel_spread`, `go_parallel_close`, `go_parallel_master`, `pthread_create`, `pthread_join`, `OMP_TESTSUITE_H`, `LOOPCOUNT`, `REPETITIONS`, `SLEEPTIME`, `NUM_TASKS`, `MAX_TASKS_PER_THREAD`.

## Control Flow
This file is included or loaded by other tests; its control flow is exposed through helper functions, declarations, or configuration callbacks rather than a standalone `main`. The visible local call graph is centered on `go_parallel`, `go_parallel_nthreads`, `go_parallel_spread`, `go_parallel_close`, `go_parallel_master`, `pthread_create`, `pthread_join`. The OpenMP regions/directives that drive the behavior are `  #pragma omp parallel`, `    #pragma omp atomic`, `  #pragma omp parallel num_threads(nthreads)`, `  #pragma omp parallel proc_bind(spread)`, `  #pragma omp parallel proc_bind(close)`, `  #pragma omp parallel proc_bind(master)`. The test additionally creates pthread roots before or around OpenMP entry, so ordering is coordinated by shared flags and joins.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `stdlib.h`, `omp.h`, `windows.h`, `pthread.h`. Important environment/configuration symbols referenced include `OMP_TESTSUITE_H`, `LOOPCOUNT`, `REPETITIONS`, `SLEEPTIME`, `NUM_TASKS`, `MAX_TASKS_PER_THREAD`, `EXIT_FAILURE`, `EXIT_SUCCESS`, `HANDLE`, `DWORD`, `WINAPI`, `LPVOID`, `NULL`, `INFINITE`, `WAIT_FAILED`.

## Integration Points
The file has no direct `RUN:` line and is integrated by inclusion or import from other tests.

## Risks
- Concurrency regressions may appear as rare hangs, lost updates, or nondeterministic traces rather than simple compile failures.

## Test/Build Signals
- No standalone lit build/run signal is present; validation occurs through files that include or import this helper.
