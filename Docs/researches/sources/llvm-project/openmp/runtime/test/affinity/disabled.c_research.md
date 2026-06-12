# Research: sources/llvm-project/openmp/runtime/test/affinity/disabled.c

## Purpose
This test verifies that explicitly disabled `KMP_AFFINITY` modes do not break normal OpenMP parallel execution.

## Important APIs/data structures
The test uses an OpenMP parallel reduction over `a`, `omp_get_thread_num`, `omp_get_num_threads`, and environment values `KMP_AFFINITY=disabled` and `KMP_AFFINITY=disabled,reset`.

## Control flow
The parallel region sums thread numbers into `a` and records the team size in a single region. After the region, the expected arithmetic sum `nthreads * (nthreads - 1) / 2` is compared with `a`; mismatch prints a diagnostic and exits with failure.

## Dependencies
It depends on OpenMP compilation, the runtime accepting disabled affinity syntax, and the `affinity` lit feature.

## Integration points
This is a parser and behavior guard for legacy `KMP_AFFINITY` options. It ensures disabling affinity still leaves team creation and reductions functional.

## Risks
The test does not inspect actual affinity state; it only catches disabled-mode regressions that affect execution correctness or option parsing.

## Test/build signals
Lit compiles once and runs twice, with `KMP_AFFINITY=disabled` and `KMP_AFFINITY=disabled,reset`. Both runs must exit successfully.
