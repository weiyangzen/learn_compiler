# Research: sources/llvm-project/openmp/device/include/Mapping.h

## Purpose
This header declares GPU topology and execution-mode mapping helpers used by the OpenMP device runtime.

## Important APIs/Data Structures
`ompx::mapping` defines dimension constants `DIM_X/Y/Z`, `MaxThreadsPerTeam`, initialization and mode queries, main/initial-thread predicates, warp leader/mask helpers, thread/block/grid size and ID queries, team-thread limits, and processor-element count.

## Control Flow
The header is declarative. Implementations use GPU intrinsics in `Mapping.cpp` and cached `IsSPMDMode` state initialized during kernel startup.

## Dependencies
It includes `DeviceTypes.h` and depends on `gpuintrin.h` through implementation.

## Integration Points
State initialization, generic state machine routing, parallel team sizing, reductions, synchronization, and worksharing all rely on mapping functions.

## Risks
Generic mode reserves the final warp for master/control behavior. Incorrect mapping logic can deadlock barriers or misassign work.

## Test/Build Signals
Build validates target intrinsic availability. Offload tests involving SPMD/generic kernels, barriers, and worksharing are the runtime signal.
