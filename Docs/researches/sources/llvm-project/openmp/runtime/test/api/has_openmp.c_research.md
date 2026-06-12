# Research: sources/llvm-project/openmp/runtime/test/api/has_openmp.c

## Purpose
This OpenMP runtime API test checks that the OpenMP compile/runtime environment exposes the expected `_OPENMP` macro path.

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `stdlib.h`, `omp_testsuite.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_testsuite`.
- OpenMP directives used: none.
- Local helpers, macros, or test entry points: `test_has_openmp`, `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `test_has_openmp`, `main`.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `stdlib.h`, `omp_testsuite.h`. Important environment/configuration symbols referenced include `RUN`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It uses the classic `omp_testsuite.h` helpers for result reporting and repeated test execution.

## Risks
- The main risk is drift between OpenMP specification expectations, compiler support, and the libomp lit harness substitutions.

## Test/Build Signals
- RUN: // RUN: %libomp-compile-and-run
