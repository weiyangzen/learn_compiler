# Research: sources/llvm-project/openmp/device/src/Reduction.cpp

## Purpose
This file implements device-side OpenMP reduction algorithms for parallel and teams reductions.

## Important APIs/Data Structures
Key helpers are `gpu_regular_warp_reduce`, `gpu_irregular_warp_reduce`, `gpu_irregular_simd_reduce`, `nvptx_parallel_reduce_nowait`, `roundToWarpsize`, and `kmpcMin`. Exported APIs are `__kmpc_nvptx_parallel_reduce_nowait_v2`, `__kmpc_nvptx_teams_reduce_nowait_v2`, and `__kmpc_reduction_get_fixed_buffer`.

## Control Flow
Parallel reduction first reduces within warps, optionally copies warp leaders to shared storage, and reduces in warp 0. Teams reduction uses per-launch counters and a global buffer to process teams in chunks of `num_of_records`, lets the last team combine intermediate results, and returns `1` only for the thread/team that owns the final result.

## Dependencies
It depends on mapping, state launch environment fields (`ReductionIterCnt`, `ReductionCnt`, `ReductionBuffer`), synchronization/fences/atomics, OpenMP thread/team query APIs, and compiler-provided reduction callbacks.

## Integration Points
Compiler-generated reduction code passes shuffle/copy/list callbacks into these entry points. The runtime launch environment supplies fixed buffers and counters.

## Risks
The algorithms are sensitive to active lane masks, warp size, SPMD versus generic mode, and memory ordering. Counter reuse must be reset exactly by the final team.

## Test/Build Signals
OpenMP target reductions over teams/parallel regions are the direct behavioral tests. Failures show as wrong reduction values or hangs in chunk progress.
