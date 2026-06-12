# Research: sources/llvm-project/openmp/runtime/test/affinity/format/nested_mixed.c

## Purpose
This test checks affinity display field values through a mixed nesting pattern of serialized and parallel regions.

## Important APIs/data structures
It uses `omp_set_affinity_format`, `omp_set_nested`, direct `#pragma omp parallel num_threads(...)` regions, `go_parallel_nthreads`, and format fields for nesting level, ancestor thread, thread number, and team size.

## Control flow
The program starts with a one-thread parallel region, creates a two-thread helper team, enters a two-thread nested region containing a one-thread nested region that creates two-thread helpers, then returns through additional one- and two-thread helper calls. Checks cover levels 1 through 4 and varying team sizes.

## Dependencies
It depends on `OMP_DISPLAY_AFFINITY=true`, `omp_testsuite.h`, and `check.py`.

## Integration points
This exercises formatter state across nested and serialized transitions, where OpenMP levels and ancestor thread numbers can be easy to misreport.

## Risks
The test uses regex ranges for ancestor values, so it validates shape more than exact lineage. Output ordering is intentionally flexible through the checker.

## Test/build signals
Lit must observe the expected display groups for levels 1, 2, 3, and 4 with matching team sizes.
