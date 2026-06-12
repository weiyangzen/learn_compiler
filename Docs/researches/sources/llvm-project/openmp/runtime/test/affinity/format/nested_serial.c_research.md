# Research: sources/llvm-project/openmp/runtime/test/affinity/format/nested_serial.c

## Purpose
This test validates affinity display fields when nested regions are all single-threaded.

## Important APIs/data structures
It uses `omp_set_affinity_format`, `omp_set_nested`, nested `num_threads(1)` regions, `go_parallel_nthreads(1)`, and fields `%L`, `%a`, `%n`, and `%N`.

## Control flow
The program enters a one-thread region, runs one-thread helper regions at multiple depths, creates an explicit nested one-thread region that itself runs a helper, exits back outward, then runs two final top-level one-thread helpers. Checks expect levels 1, 2, 3, 2, and 1 with all thread and ancestor ids zero.

## Dependencies
It depends on display enabled through `OMP_DISPLAY_AFFINITY=true`, `omp_testsuite.h`, and `check.py`.

## Integration points
This targets serialized nested-team accounting in the affinity formatter, independent of real placement changes.

## Risks
Serialized parallel regions can have subtle level semantics depending on OpenMP settings. This test assumes nested parallelism is enabled and single-thread teams still report their nesting levels.

## Test/build signals
The lit run succeeds when `check.py` matches the five expected one-thread output groups.
