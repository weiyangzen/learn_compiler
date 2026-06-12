# Research: sources/llvm-project/openmp/runtime/test/parallel/omp_parallel_num_threads.c

## Purpose
Parallel construct testsuite case for requested team sizes, including fixed counts, lists, strict behavior, and runtime interaction with available threads.

## Important APIs/Data Structures
- Includes `<stdio.h>`, `"omp_testsuite.h"`.
- Important callable APIs/functions include `test_omp_parallel_num_threads`, `omp_get_num_threads`.
- Uses OpenMP runtime APIs: `omp_get_num_threads`.
- OpenMP constructs exercised include `#pragma omp parallel`, `#pragma omp master`, `#pragma omp parallel reduction(+:num_failed) num_threads(threads)`, `#pragma omp atomic`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- A `single` or `master` region restricts task creation/control logic to one encountering thread so dependency and callback ordering remains analyzable.

## Dependencies
- Lit directive: `RUN: %libomp-compile-and-run`.
- Header dependencies are `<stdio.h>`, `"omp_testsuite.h"`.
- Depends on the OpenMP testsuite helper macros and result conventions from `omp_testsuite.h`.

## Integration Points
- Integrates with omp_testsuite-style helpers, libomp lit compile/run substitutions, and runtime environment handling for thread counts and nested parallelism.

## Risks
- Parallel tests are sensitive to dynamic teams, nesting limits, thread-count availability, and compiler support for clause lowering.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile-and-run`.
- This test primarily relies on successful compilation/execution and process exit status rather than FileCheck output matching.
