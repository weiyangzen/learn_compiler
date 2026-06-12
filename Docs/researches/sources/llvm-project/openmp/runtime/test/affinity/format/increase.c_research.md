# Research: sources/llvm-project/openmp/runtime/test/affinity/format/increase.c

## Purpose
This test verifies affinity display behavior as team sizes grow and shrink across repeated parallel regions.

## Important APIs/data structures
It uses `omp_set_affinity_format`, `go_parallel_nthreads`, and `get_exit_value` from `omp_testsuite.h`, with output validated by `check.py`.

## Control flow
The program sets a format containing level, thread number, and team size. It then runs parallel regions with 4, 8, 6, 9, and 2 threads. The comments describe expected display behavior for new threads, but the check patterns validate output for all listed team sizes.

## Dependencies
It depends on `OMP_DISPLAY_AFFINITY=true`, `omp_testsuite.h`, and the format output checker.

## Integration points
This guards affinity display state across thread-pool reuse and expansion, where newly created or reused threads must still produce the expected display lines.

## Risks
Thread-pool behavior and display-once semantics are implementation-sensitive. The checker validates presence of patterns rather than exact chronological ordering.

## Test/build signals
Lit compiles, runs with display enabled, and `check.py` must match the five groups of expected `TESTER` output.
