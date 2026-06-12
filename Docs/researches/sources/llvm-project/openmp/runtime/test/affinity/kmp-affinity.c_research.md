# Research: sources/llvm-project/openmp/runtime/test/affinity/kmp-affinity.c

## Purpose
This Linux test verifies that legacy `KMP_AFFINITY` granularity options produce OpenMP places consistent with OS topology.

## Important APIs/data structures
It uses `place_list_t`, `topology_alloc_type_places`, `topology_alloc_openmp_places`, `topology_using_full_mask`, `affinity_mask_equal`, and parses `KMP_AFFINITY` for `thread`, `core`, or `socket`.

## Control flow
The test skips if the current thread cannot access all logical CPUs. It derives the expected place type from `KMP_AFFINITY`, constructs expected topology places from Linux `/sys`, obtains runtime OpenMP places, and checks every runtime place appears in the expected topology list.

## Dependencies
It depends on Linux topology files, `sched_getaffinity`, full CPU access, and three lit runs using `granularity=thread,compact`, `granularity=core,compact`, and `granularity=socket,compact`.

## Integration points
This bridges legacy Intel affinity syntax to the OpenMP places API and catches mismatches in topology discovery or place construction.

## Risks
The comparison is one-way: it verifies runtime places are valid topology places, not that all expected places are present. Systems with nonuniform or unusual topology may skip or fail depending on `/sys` data.

## Test/build signals
All three lit runs must exit successfully, either by passing comparisons or by explicitly skipping due to constrained CPU access.
