# Research: sources/llvm-project/openmp/runtime/test/parallel/omp_nested.c

## Purpose
Parallel construct test for nested parallelism behavior and runtime controls around active levels and team formation.

## Important APIs/Data Structures
- Includes `<stdio.h>`, `"omp_testsuite.h"`.
- Important callable APIs/functions include `test_omp_nested`, `omp_get_max_threads`, `omp_set_num_threads`, `omp_set_nested`, `omp_set_max_active_levels`, `omp_get_supported_active_levels`.
- Uses OpenMP runtime APIs: `omp_get_max_threads`, `omp_set_num_threads`, `omp_set_nested`, `omp_set_max_active_levels`, `omp_get_supported_active_levels`.
- OpenMP constructs exercised include `#pragma omp parallel shared(counter)`, `#pragma omp critical`, `#pragma omp parallel`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.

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
