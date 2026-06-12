# Research: sources/llvm-project/openmp/runtime/test/affinity/kmp-hw-subset.c

## Purpose
This Linux test verifies that relative `KMP_HW_SUBSET` restrictions reduce sockets, cores, and hardware threads as expected for several `OMP_PLACES` keywords.

## Important APIs/data structures
It uses topology helper `place_list_t`, `topology_obj_type_t`, topology allocation functions for threads/cores/sockets, `topology_alloc_openmp_places`, `affinity_mask_count`, and environment variable `RUN_OUT_OF_ORDER`.

## Control flow
The test builds topology lists for hardware threads, cores, and sockets, skips one-thread or invalid/nonuniform topologies, computes half of each resource layer where possible, sets `KMP_HW_SUBSET` either in normal `s,c,t` order or out-of-order `t,s,c`, then compares OpenMP places against expected total place count and processors per place for the active `OMP_PLACES` type.

## Dependencies
It depends on Linux `/sys` topology data, full process CPU mask, `OMP_PLACES` values threads, cores, and sockets, and `setenv` support.

## Integration points
This tests the runtime hardware-subset parser, topology pruning, and generated OpenMP place list across each topology layer.

## Risks
The test skips nonuniform hardware, so complex machines may not exercise the assertions. It checks counts rather than exact processor identities. The diagnostic string says "half" even when a one-element layer cannot be halved.

## Test/build signals
Lit compiles with `-D_GNU_SOURCE` and runs four environments, including an out-of-order syntax case. Each run must pass or explicitly skip.
