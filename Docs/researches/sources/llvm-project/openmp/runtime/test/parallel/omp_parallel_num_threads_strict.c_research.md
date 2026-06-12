# Research: sources/llvm-project/openmp/runtime/test/parallel/omp_parallel_num_threads_strict.c

## Purpose
Parallel construct testsuite case for requested team sizes, including fixed counts, lists, strict behavior, and runtime interaction with available threads.

## Important APIs/Data Structures
- Includes `<stdio.h>`, `"omp_testsuite.h"`.
- Important callable APIs/functions include `__kmpc_global_thread_num`, `__kmpc_push_num_threads_list`, `__kmpc_push_num_threads_strict`, `__kmpc_push_num_threads_list_strict`, `test_omp_parallel_num_threads_strict`, `omp_get_num_threads`.
- Uses direct libomp internal runtime entry points: `__kmpc_global_thread_num`, `__kmpc_push_num_threads_list`, `__kmpc_push_num_threads_strict`, `__kmpc_push_num_threads_list_strict`.
- Uses OpenMP runtime APIs: `omp_get_num_threads`.
- OpenMP constructs exercised include `#pragma omp parallel reduction(+ : num_failed) num_threads(22)`, `#pragma omp single`, `#pragma omp parallel reduction(+ : num_failed) // num_threads(strict:4)`, `#pragma omp parallel reduction(+ : num_failed)`, `#pragma omp parallel reduction(+ : num_failed) // num_threads(strict:21)`, `#pragma omp parallel reduction(+ : num_failed) // 2nd level`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- A `single` or `master` region restricts task creation/control logic to one encountering thread so dependency and callback ordering remains analyzable.
- For internal-ABI coverage, the test manually allocates libomp task objects and submits them with dependency metadata, emulating compiler code generation.

## Dependencies
- Lit directive: `RUN: %libomp-compile && env OMP_NUM_THREADS=2,2,2,2,2 OMP_THREAD_LIMIT=16 \`.
- Lit directive: `RUN: %libomp-run`.
- Header dependencies are `<stdio.h>`, `"omp_testsuite.h"`.
- Depends on the OpenMP testsuite helper macros and result conventions from `omp_testsuite.h`.

## Integration Points
- Integrates with omp_testsuite-style helpers, libomp lit compile/run substitutions, and runtime environment handling for thread counts and nested parallelism.
- Runtime integration is parameterized by environment variables `OMP_NUM_THREADS`.
- Direct `__kmpc_*` calls couple the test to libomp internal ABI and validate paths that compiler-generated OpenMP usually exercises indirectly.

## Risks
- Parallel tests are sensitive to dynamic teams, nesting limits, thread-count availability, and compiler support for clause lowering.
- Internal structure layouts and flags are not stable public API; libomp ABI changes can require synchronized test updates.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile && env OMP_NUM_THREADS=2,2,2,2,2 OMP_THREAD_LIMIT=16 \`; `RUN: %libomp-run`.
- This test primarily relies on successful compilation/execution and process exit status rather than FileCheck output matching.
