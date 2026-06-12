# Research: sources/llvm-project/openmp/runtime/test/affinity/format/nested.c

## Purpose
This test validates affinity display fields inside nested parallel regions with explicit `OMP_PROC_BIND=spread,close`.

## Important APIs/data structures
It uses `omp_set_affinity_format`, `omp_set_nested`, an outer four-thread parallel region, `go_parallel_nthreads(3)`, and format fields `%L`, `%a`, `%n`, and `%N`.

## Control flow
The program enables nested parallelism, starts a four-thread outer region, and each outer thread calls a helper that creates a three-thread nested region. Output checks expect one level-1 four-thread group and four level-2 three-thread groups with ancestor thread numbers in the outer range.

## Dependencies
It depends on the `affinity` lit feature, `OMP_DISPLAY_AFFINITY=true`, `OMP_PLACES=threads`, `OMP_PROC_BIND=spread,close`, and `check.py`.

## Integration points
The test covers formatter access to nested-team metadata and ancestor-thread values while affinity partitioning is active.

## Risks
Output order is nondeterministic and handled by `check.py`. Systems without affinity support skip the test. Changes to nested-level reporting or ancestor semantics would require check updates.

## Test/build signals
The lit run must match all `CHECK` patterns for outer and inner teams and exit with `get_exit_value()`.
