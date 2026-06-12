# Research: sources/llvm-project/openmp/runtime/test/affinity/bug-nested.c

## Purpose
This regression test checks that nested parallel regions with affinity enabled and inner `proc_bind(close)` do not fail or deadlock.

## Important APIs/data structures
The test uses `omp_set_nested`, nested `#pragma omp parallel num_threads(2)`, an inner `proc_bind(close)` clause, and an atomic increment of `a`. It uses `REPETITIONS` from `omp_testsuite.h`.

## Control flow
`main` repeats `test_nested_affinity_bug`. The test enables nested parallelism, starts a two-thread outer team, each outer thread starts a two-thread inner team with close binding, and each inner thread atomically increments a shared counter. The function returns success unconditionally if execution completes.

## Dependencies
It depends on libomp compilation, OpenMP nested parallel support, affinity parsing through `KMP_AFFINITY=compact`, and `omp_testsuite.h`.

## Integration points
The test exercises the runtime's nested team creation and affinity partitioning paths, especially interactions between legacy `KMP_AFFINITY` and OpenMP `proc_bind`.

## Risks
Because it only checks completion, it catches crashes, hangs, and severe runtime errors but not incorrect placement. Deprecation of `omp_set_nested` may require preserving compatibility behavior.

## Test/build signals
Lit compiles the file and runs it with `KMP_AFFINITY=compact`. A zero process exit is the success signal.
