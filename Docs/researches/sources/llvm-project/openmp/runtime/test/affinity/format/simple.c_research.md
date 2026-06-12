# Research: sources/llvm-project/openmp/runtime/test/affinity/format/simple.c

## Purpose
This is the baseline affinity display-format test for disabled display and several fixed team sizes.

## Important APIs/data structures
It uses `omp_set_affinity_format`, `go_parallel`, `get_exit_value`, and fields `%L`, `%n`, and `%N`. Lit runs it with `OMP_NUM_THREADS` values 1, 2, 3, 4, and 8.

## Control flow
The program sets a simple `TESTER` format and invokes `go_parallel` twice. Different lit RUN lines verify no output when display is false and expected output for each requested thread count when display is true.

## Dependencies
It depends on `OMP_DISPLAY_AFFINITY`, `OMP_NUM_THREADS`, `omp_testsuite.h`, and `check.py`.

## Integration points
This anchors the behavior expected by more complex affinity-format tests in the same directory.

## Risks
If runtime display-once or thread-pool display policy changes, expected output counts may need adjustment. The test does not inspect actual CPU affinity.

## Test/build signals
Six lit runs must pass: one `NO_OUTPUT` run and five display-enabled runs with exact regex groups by team size.
