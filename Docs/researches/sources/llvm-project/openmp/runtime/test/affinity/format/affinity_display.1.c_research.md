# Research: sources/llvm-project/openmp/runtime/test/affinity/format/affinity_display.1.c

## Purpose
This example-style test validates OpenMP affinity display and capture APIs under explicit places and four threads.

## Important APIs/data structures
It uses `omp_display_affinity`, `omp_get_affinity_format`, `omp_set_affinity_format`, `omp_capture_affinity`, `omp_get_max_threads`, and heap buffers for captured strings. The lit checks are parsed by `format/check.py`.

## Control flow
The program first displays affinity with the default format, enters a parallel region that triggers display output, reads and prints the default format, sets a custom format, allocates per-thread buffers, captures each thread's affinity inside a parallel region, tracks the largest required buffer, then prints captured strings.

## Dependencies
It depends on OpenMP 5 affinity-format APIs, `OMP_DISPLAY_AFFINITY=TRUE`, `OMP_NUM_THREADS=4`, an explicit `OMP_PLACES` list, and Python check script matching regex output.

## Integration points
The test verifies the runtime user-facing affinity reporting path and checks consistency between display and capture APIs. It also validates format modifiers for host, thread number, and affinity set.

## Risks
Output is platform-sensitive because affinity sets can be unavailable or represented as `undefined`. The fixed buffer sizes intentionally test truncation reporting but may hide formatting changes unless checks are updated.

## Test/build signals
Lit compiles, runs with display enabled and explicit places, pipes output to `check.py` with prefix `CHECK`, and expects all regex lines to match without extra output.
