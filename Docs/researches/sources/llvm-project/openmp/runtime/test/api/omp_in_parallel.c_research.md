# Research: sources/llvm-project/openmp/runtime/test/api/omp_in_parallel.c

## Purpose
This OpenMP runtime API test checks parallel-region detection across serial and parallel execution. The source comments also state: the test requires more than 1 thread to pass

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `omp_testsuite.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_testsuite`, `omp_in_parallel`, `omp_set_dynamic`, `omp_get_max_threads`, `omp_set_num_threads`.
- OpenMP directives used: `
  #pragma omp parallel`, `    #pragma omp single`.
- Local helpers, macros, or test entry points: `test_omp_in_parallel`, `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `test_omp_in_parallel`, `main`. The OpenMP regions/directives that drive the behavior are `
  #pragma omp parallel`, `    #pragma omp single`.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `omp_testsuite.h`. Important environment/configuration symbols referenced include `RUN`, `REPETITIONS`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It uses the classic `omp_testsuite.h` helpers for result reporting and repeated test execution.

## Risks
- The main risk is drift between OpenMP specification expectations, compiler support, and the libomp lit harness substitutions.

## Test/Build Signals
- RUN: // RUN: %libomp-compile-and-run
