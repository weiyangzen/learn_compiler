# Research: sources/llvm-project/mlir/lib/Dialect/AMDGPU/Transforms/MemoryAccessOpInterfacesImpl.cpp

## Purpose
Registers external implementations of memref memory access interfaces for AMDGPU operations so generic memref/indexing transforms can inspect and rewrite AMDGPU accesses.

## Important APIs/data structures
`registerMemoryAccessOpInterfacesExternalModels` attaches models for `IndexedAccessOpInterface` and `IndexedMemCopyOpInterface`. Models include `TransposeLoadAccess`, `BaseAndIndicesAccess`, `DescriptorAtomicBarrierAccess`, `GatherToLDSCopy`, `GlobalLoadAsyncToLDSCopy`, and `DmaBaseCopy`.

## Control Flow
The registry extension runs when `AMDGPUDialect` is loaded and attaches interfaces to promised operations. Each model exposes accessed memrefs, index operands, accessed shapes, in-place memref/index update methods, and inbounds guarantees.

## Dependencies
Depends on AMDGPU dialect, AMDGPU memory-space utilities, MemRef memory access interfaces, dialect registry, operation APIs, and rewriter support.

## Integration Points
Fulfills promised interfaces declared in `AMDGPUDialect.cpp`. Enables passes such as memref alias folding or index adjustment to operate on AMDGPU transpose loads, DMA descriptors, barriers, and LDS copy ops.

## Risks
Inbounds flags encode semantic assumptions; for example fat raw buffer sources and masked async LDS destinations are not always inbounds. Incorrect update methods can desynchronize operands and indices. Interface registration must be available in contexts that query promised interfaces.

## Test/build signals
Tests should query interfaces after registration, run memref alias/index folding over AMDGPU ops, and verify special inbounds behavior for fat raw buffers and masked `GlobalLoadAsyncToLDSOp`.
