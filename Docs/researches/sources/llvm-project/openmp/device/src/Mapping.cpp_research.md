# Research: sources/llvm-project/openmp/device/src/Mapping.cpp

## Purpose
This file implements GPU topology, lane, block, grid, and execution-mode mapping helpers for the OpenMP device runtime.

## Important APIs/Data Structures
It implements `mapping::*` functions for main/initial thread detection, lane masks, warp/block/grid IDs and sizes, max team threads, processor elements, and SPMD mode state. It also exports C ABI helpers such as `__kmpc_get_hardware_thread_id_in_block`, `ompx_thread_id`, `ompx_block_id`, and shuffle/ballot wrappers.

## Control Flow
Generic mode reserves the last warp for the main thread/control path. `mapping::init` stores `IsSPMDMode` from the initial thread. Topology queries forward to `__gpu_*` intrinsics and assert bounds where relevant. Non-NVPTX lane masks are computed from active masks and lane IDs.

## Dependencies
It depends on `gpuintrin.h`, `DeviceUtils`, `Interface`, and `State`. AMDGPU defines an ABI version alias for workgroup-size handling.

## Integration Points
Kernel initialization, parallelism, state queries, reductions, barriers, dynamic scheduling, and target-language builtins all use mapping helpers.

## Risks
The main-thread choice and max-team-thread calculation are central to generic mode. Errors can cause incorrect team sizes, missed work, or barrier deadlocks.

## Test/Build Signals
Target compilation validates intrinsic availability. Runtime signals include correct `omp_get_thread_num`, `omp_get_team_num`, and loop/reduction behavior.
