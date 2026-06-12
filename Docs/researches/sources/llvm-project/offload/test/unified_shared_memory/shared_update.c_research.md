# Research: sources/llvm-project/offload/test/unified_shared_memory/shared_update.c

## Purpose
Baseline unified shared memory test showing that implicit mappings use shared host addresses and make host/device updates mutually visible.

## Important APIs/data structures
Uses heap and stack arrays, implicit target access under `#pragma omp requires unified_shared_memory`, and mapped pointer variables to compare host/device addresses.

## Control flow
A target region captures addresses and increments arrays, host code verifies the same addresses and visible device updates, host then increments arrays and a second target verifies those host updates.

## Dependencies
Depends on OpenMP unified shared memory support, libomptarget runtime APIs, lit substitutions, FileCheck, and backend feature gates such as `unified_shared_memory`.

## Integration points
Integrated into the OpenMP offload lit suite for unified shared memory semantics and runtime mapping behavior.

## Risks
Disabled on backends with known USM/runtime crashes. Since it tests shared-address behavior, any runtime choice to materialize copies would break the expected output.

## Test/build signals
Checks matching addresses, updated values after device work, updated values visible inside the later target region, and final `Done!`.

## Source notes
This report covers only `sources/llvm-project/offload/test/unified_shared_memory/shared_update.c` (111 source lines) from work item `group_006395`.
