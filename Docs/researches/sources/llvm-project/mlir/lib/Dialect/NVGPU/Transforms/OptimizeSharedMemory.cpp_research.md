# Research: sources/llvm-project/mlir/lib/Dialect/NVGPU/Transforms/OptimizeSharedMemory.cpp

## Purpose
This file implements the NVGPU shared-memory access optimization pass. It rewrites indices of shared-memory reads and writes with an XOR-style permutation to reduce shared-memory bank conflicts for supported memrefs.

## Important APIs/data structures
- `optimizeSharedMemoryReadsAndWrites(Operation *parentOp, Value memrefValue)` is the exported transformation routine.
- `OptimizeSharedMemoryPass` is generated from `OptimizeSharedMemoryBase` and exposed by `createOptimizeSharedMemoryPass`.
- `permuteVectorOffset` computes the target-dimension permutation from source/target indices, memref shape, element bit width, 128-byte shared-memory line size, and 128-bit vector size assumptions.
- `getShmReadAndWriteOps` collects supported memory-effecting operations that access the shared memref.

## Control Flow
The exported optimization first validates that the value is a non-0D shared-memory `MemRefType` with scalar int/float element type and no subviews in the parent operation. It checks row size and rows-per-line heuristics to decide whether permutation is useful. It then collects supported read operations (`memref.load`, `vector.load`, `nvgpu.ldmatrix`) and write operations (`memref.store`, `vector.store`, `nvgpu.device_async_copy`) with at least two indices. For each write and read, it rebuilds the last index using the penultimate index as the permutation source and mutates the operation indices in place.

## Dependencies
The file depends on generated NVGPU pass declarations, arith bitwise operations, memref, vector, NVGPU dialect operations, NVGPU transform utilities (`getIndices`, `setIndices`), memory-effect interfaces, and LLVM math helpers.

## Integration Points
The pass walks shared-memory `memref.alloc` operations inside the pass target and applies the exported helper. It cooperates with async-copy generation and ldmatrix lowering because those operations are included in the supported read/write sets through utility accessors.

## Risks
The transformation rejects any subview in the parent operation, not just subviews of the target memref, because it avoids alias analysis. It assumes static target row size and power-of-two-style log computations for the last dimension. Unsupported access operations cause the whole memref optimization to fail. The pass returns early on the first failed shared-memory alloc rather than continuing to later allocs, so one unsupported allocation can skip others.

## Test/build signals
Tests should verify index permutation on supported load/store/ldmatrix/async-copy mixes, no-op/failure behavior for dynamic or 0D memrefs, vector element memrefs, subviews, unsupported access ops, and cases where rows per line make permutation unnecessary. Build coverage requires generated `Passes.h.inc` and the `MLIRNVGPUTransforms` target links.
