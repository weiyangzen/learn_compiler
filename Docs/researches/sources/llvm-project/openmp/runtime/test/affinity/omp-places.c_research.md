# Research: sources/llvm-project/openmp/runtime/test/affinity/omp-places.c

## Purpose
This Linux test verifies that OpenMP `OMP_PLACES` keywords map to OS topology-derived thread, core, and socket place lists.

## Important APIs/data structures
It uses `place_list_t`, `topology_alloc_type_places`, `topology_alloc_openmp_places`, `topology_using_full_mask`, `affinity_mask_equal`, and `topology_print_places`.

## Control flow
The test skips if the process does not have access to all logical processors. `check_places` reads `OMP_PLACES`, builds the expected topology list for `threads`, `cores`, or `sockets`, obtains the runtime OpenMP places list, and compares the two lists ignoring order. Differences print both place lists.

## Dependencies
It depends on Linux sysfs topology files, full CPU affinity mask, OpenMP place APIs, and lit runs for all three keywords.

## Integration points
This is a direct conformance test for runtime implementation of `OMP_PLACES` keyword expansion.

## Risks
Order-insensitive comparison is intentional but means ordering regressions are not caught. The test only supports the three keyword values and Linux topology helpers.

## Test/build signals
Lit compiles with `-D_GNU_SOURCE` and runs under `OMP_PLACES=threads`, `cores`, and `sockets`. Each run must pass or skip due to constrained CPU access.
