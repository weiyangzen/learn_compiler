# Research: sources/llvm-project/openmp/runtime/test/affinity/libomp_test_affinity.h

## Purpose
This header provides Linux affinity-mask helper utilities used by libomp affinity tests.

## Important APIs/data structures
It defines `affinity_mask_t` with `setsize` and `cpu_set_t *set`, `AFFINITY_MAX_CPUS`, and helpers `affinity_mask_alloc`, `affinity_mask_free`, `affinity_mask_zero`, `affinity_mask_copy`, `affinity_mask_set`, `affinity_mask_clr`, `affinity_mask_isset`, `affinity_mask_count`, `affinity_mask_equal`, `get_thread_affinity`, `set_thread_affinity`, and `affinity_mask_snprintf`.

## Control flow
Allocation computes a `CPU_ALLOC_SIZE`, allocates a dynamic CPU set and wrapper struct, and clears the set. Mask operations delegate to glibc `CPU_*_S` macros. Thread affinity wrappers call `sched_getaffinity` and `sched_setaffinity`, terminating on failure. String formatting emits braces, comma-separated CPUs, and ranges for runs of at least three consecutive CPUs while tracking the required output length.

## Dependencies
It defines `_GNU_SOURCE` and depends on GNU CPU affinity APIs from `sched.h`, plus `stdio`, `stdlib`, and `string.h`. On VE, it caps CPU count at 512 to avoid oversized-buffer issues.

## Integration points
The affinity and topology tests include this header to compare runtime OpenMP places against actual OS affinity masks and to format diagnostics.

## Risks
The wrapper leaks the `affinity_mask_t` struct in `affinity_mask_free` because it frees only `mask->set`; callers would need to free the wrapper separately but currently do not. The fixed maximum CPU count can miss systems with more logical CPUs than `AFFINITY_MAX_CPUS`.

## Test/build signals
Build signals are successful compilation with `-D_GNU_SOURCE` on Linux. Runtime signals are all affinity tests that call `sched_getaffinity`, `sched_setaffinity`, and mask comparisons.
