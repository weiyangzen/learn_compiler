# Research: sources/llvm-project/openmp/runtime/test/api/omp_get_num_devices.c

## Purpose
This OpenMP runtime API test verifies that the number of OpenMP target devices is nonnegative and internally consistent. The source comments also state: Linking fails for icc 18

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `omp_testsuite.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_testsuite`, `omp_get_device_num`, `omp_get_num_devices`.
- OpenMP directives used: none.
- Local helpers, macros, or test entry points: `test_omp_get_num_devices`, `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `test_omp_get_num_devices`, `main`.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `omp_testsuite.h`. Unsupported configurations are declared in-source: // UNSUPPORTED: icc-18. Important environment/configuration symbols referenced include `RUN`, `UNSUPPORTED`, `REPETITIONS`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It uses the classic `omp_testsuite.h` helpers for result reporting and repeated test execution.

## Risks
- The main risk is drift between OpenMP specification expectations, compiler support, and the libomp lit harness substitutions.

## Test/Build Signals
- RUN: // RUN: %libomp-compile-and-run
- UNSUPPORTED: // UNSUPPORTED: icc-18
