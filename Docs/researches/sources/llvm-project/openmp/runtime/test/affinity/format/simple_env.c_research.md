# Research: sources/llvm-project/openmp/runtime/test/affinity/format/simple_env.c

## Purpose
This test verifies that `OMP_AFFINITY_FORMAT` from the environment controls display formatting.

## Important APIs/data structures
The program uses `go_parallel`, `get_exit_value`, and no direct `omp_set_affinity_format` call. The lit environment sets `OMP_AFFINITY_FORMAT='TESTER-ENV: tl:%L tn:%n nt:%N'`.

## Control flow
The program runs two generic parallel helper regions. With display enabled and eight threads, output is expected to use the environment-provided format.

## Dependencies
It depends on `OMP_DISPLAY_AFFINITY=true`, `OMP_AFFINITY_FORMAT`, `OMP_NUM_THREADS=8`, `omp_testsuite.h`, and `check.py`.

## Integration points
This guards environment variable parsing and its connection to the same formatter used by the API tests.

## Risks
It validates only one environment format and one team size. Runtime precedence changes between API-set and environment-set formats are not covered here.

## Test/build signals
Lit must match eight output lines with the `TESTER-ENV` prefix and thread ids 0 through 7.
