# Research: sources/llvm-project/openmp/runtime/test/affinity/kmp-abs-hw-subset.c

## Purpose
This Linux test verifies absolute `KMP_HW_SUBSET` syntax with thread counts and offsets against `OMP_PLACES=threads`.

## Important APIs/data structures
It uses helper types `place_list_t` and `topology_obj_type_t`, `topology_alloc_type_places`, `topology_alloc_openmp_places`, `topology_using_full_mask`, `affinity_mask_count`, and environment functions `getenv` and `setenv`.

## Control flow
`main` requires two command-line arguments: requested thread count and offset. It skips if the process lacks access to all logical processors or the request exceeds available hardware threads. `check_places` sets `KMP_HW_SUBSET` to `:1s,<n>t@<offset>`, asks the runtime for OpenMP places, and verifies the number of places and that each place contains exactly one OS processor.

## Dependencies
It depends on Linux `/sys` topology helpers, `OMP_PLACES=threads`, full CPU affinity mask availability, and multiple lit runs with different `<nthreads> <offset>` pairs. The test is unsupported on s390x.

## Integration points
This validates the runtime's absolute hardware-subset parser and its effect on generated OpenMP places.

## Risks
The local variable `expected_per_place` is declared but not initialized before the diagnostic path, though the logical check expects count 1. The test skips many constrained or small-topology environments, reducing coverage.

## Test/build signals
Lit compiles with `-D_GNU_SOURCE` and runs six argument combinations under `OMP_PLACES=threads`. Successful runs either validate places or print a skip message and exit success.
