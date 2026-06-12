# Research: sources/llvm-project/openmp/runtime/test/affinity/kmp-affinity-reset.c

## Purpose
This Linux test verifies that `KMP_AFFINITY=reset,...` restores the primary thread's original affinity after parallel regions while applying affinity inside regions.

## Important APIs/data structures
It uses `affinity_mask_t`, `affinity_mask_alloc`, `get_thread_affinity`, `affinity_mask_equal`, OpenMP parallel regions, `omp_set_max_active_levels`, and helper macros that compare primary-thread affinity to the initial mask.

## Control flow
The test captures the initial affinity mask. It repeatedly enters a parallel region and checks from the master thread that affinity differs from the initial mask, then verifies after the region that affinity equals the initial mask. It repeats the pattern with nested parallelism enabled and inner nested regions.

## Dependencies
It depends on Linux `sched_getaffinity`, `OMP_NUM_THREADS=2,2`, and `KMP_AFFINITY=reset,granularity=thread,compact`.

## Integration points
This directly targets the runtime's affinity reset behavior for primary threads across normal and nested team lifetimes.

## Risks
The test assumes compact thread affinity will differ from the process's initial affinity mask; if the initial mask is already a singleton or constrained similarly, behavior may be environment-sensitive.

## Test/build signals
The lit run must complete all loops without printing an affinity equality/inequality failure.
