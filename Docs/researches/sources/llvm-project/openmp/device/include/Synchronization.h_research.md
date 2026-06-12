# Research: sources/llvm-project/openmp/device/include/Synchronization.h

## Purpose
This header declares atomic, fence, and thread/warp synchronization primitives for the OpenMP device runtime.

## Important APIs/Data Structures
It defines `atomic::OrderingTy`, `atomic::MemScopeTy`, template atomic operations (`inc`, `cas`, `add`, `load`, `store`, `mul`, `min`, `max`, bitwise operations), `atomicExchange`, fence helpers for team/kernel/system scopes, and `synchronize::init`, `warp`, `threads`, and `threadsAligned`.

## Control Flow
Most atomics directly forward to scoped Clang/GPU builtins. Floating-point min/max are implemented through integer bit casts with sign-aware routing. `threads` has target-specific paths for NVPTX, AMDGPU, and generic GPU sync.

## Dependencies
It includes `DeviceTypes.h` and `DeviceUtils.h` and relies on Clang scoped atomic builtins plus NVPTX/AMDGPU synchronization intrinsics.

## Integration Points
Used by allocation, reductions, worksharing, locks, barriers, generic state machine synchronization, and state initialization.

## Risks
Memory scope/order mismatches can create subtle data races. The `mul` helper appears to return `TypedResultVal` without assigning it, so callers would need scrutiny if introduced.

## Test/Build Signals
Compilation validates target intrinsic availability. Barrier, critical, reduction, and dynamic scheduling tests exercise these primitives indirectly.
