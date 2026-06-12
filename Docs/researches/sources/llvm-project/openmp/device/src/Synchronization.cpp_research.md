# Research: sources/llvm-project/openmp/device/src/Synchronization.cpp

## Purpose
This file implements target-specific synchronization, barriers, locks, critical sections, and OpenMP synchronization entry points for the device runtime.

## Important APIs/Data Structures
It implements `impl::namedBarrierInit`, `namedBarrier`, lock helpers, critical-lock helpers, `synchronize::init`, `synchronize::threadsAligned`, and exported APIs including `__kmpc_barrier`, `__kmpc_master`, `__kmpc_masked`, `__kmpc_single`, `__kmpc_flush`, `__kmpc_critical`, OpenMP lock functions, and `ompx_sync_block*`.

## Control Flow
AMDGPU uses a packed counter/generation named barrier and traps for general locks while supporting critical locks. NVPTX uses named barrier number 7 and atomic spin locks. SPIR-V uses workgroup-scoped atomics. Public barriers dispatch to SPMD aligned barriers or generic named barriers depending on mode and thread count.

## Dependencies
It depends on debug, device utilities, interface, mapping, state, and synchronization atomics/fences. It uses target-specific intrinsics for NVPTX, AMDGPU, and SPIR-V.

## Integration Points
Parallelism, worksharing, reductions, critical regions, and compiler-generated barriers all route here.

## Risks
Barrier algorithms require exact participation sets. Generic-mode single-thread cases degrade to flush, while multi-thread cases use named barriers; mismatched team size assumptions can hang.

## Test/Build Signals
Barrier, critical, lock, master/single/masked, and parallel-region tests exercise this file. Target-specific build failures reveal unsupported intrinsics.
