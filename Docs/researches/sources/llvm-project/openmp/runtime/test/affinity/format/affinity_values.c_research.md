# Research: sources/llvm-project/openmp/runtime/test/affinity/format/affinity_values.c

## Purpose
This test verifies that affinity-format fields `%{thread_affinity}` and `%A` report the same processor ids as OpenMP place APIs.

## Important APIs/data structures
It uses `omp_set_affinity_format`, `omp_capture_affinity`, `omp_get_place_num`, `omp_get_place_num_procs`, `omp_get_place_proc_ids`, and a parser `list_to_ids` for comma/range affinity strings.

## Control flow
For each long and short affinity field spelling, the test enters a parallel region, captures the current affinity string, obtains processor ids for the current OpenMP place, parses the string back into ids, and compares each parsed id against `omp_get_place_proc_ids` inside an ordered loop for deterministic diagnostics.

## Dependencies
It depends on the `affinity` lit feature and runs under several environments: `OMP_PROC_BIND=close` with `OMP_PLACES` set to threads, cores, and sockets, plus `KMP_AFFINITY=compact` and `scatter`.

## Integration points
This connects the formatted affinity string API to the OpenMP places API and legacy `KMP_AFFINITY` placement modes.

## Risks
The parser assumes numeric lists and ranges without braces. Runtime formatting changes to include spaces or different notation would require parser updates. The test assumes captured affinity order matches `omp_get_place_proc_ids`.

## Test/build signals
All five lit RUN lines must compile and exit successfully. Failures print the source line through the local `check` macro.
