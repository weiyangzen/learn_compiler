# Research: sources/llvm-project/openmp/runtime/test/affinity/format/nested2.c

## Purpose
This test validates affinity display with nested hot-team reuse controlled by `KMP_HOT_TEAMS_MAX_LEVEL=2`.

## Important APIs/data structures
It uses `omp_set_affinity_format`, `omp_set_nested`, an outer four-thread parallel region, repeated `go_parallel_nthreads(3)` calls inside the outer team, and a final four-thread top-level helper call.

## Control flow
After setting the format, the program enables nested parallelism and creates an outer four-thread team. Each outer thread creates two three-thread nested teams. After the outer region, it runs another four-thread region. Checks validate level-1 and level-2 output groups.

## Dependencies
It depends on `OMP_DISPLAY_AFFINITY=true`, `OMP_PLACES=threads`, `OMP_PROC_BIND=spread,close`, `KMP_HOT_TEAMS_MAX_LEVEL=2`, `omp_testsuite.h`, and `check.py`.

## Integration points
The test targets interactions between affinity display, nested parallel regions, and hot-team retention.

## Risks
The source comment notes hot-team max level must match nest depth for intuitive behavior, so runtime policy changes can affect output. The test checks display presence, not actual hardware binding.

## Test/build signals
Lit expects output for the outer four-thread team, four nested three-thread groups, and a final four-thread top-level group.
