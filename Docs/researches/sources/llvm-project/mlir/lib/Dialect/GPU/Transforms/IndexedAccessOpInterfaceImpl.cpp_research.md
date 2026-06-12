# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/IndexedAccessOpInterfaceImpl.cpp

## Purpose
Attaches `IndexedAccessOpInterface` external models to GPU subgroup MMA load/store matrix operations so generic memref passes can reason about their accessed memrefs and index operands.

## Important APIs/data structures
Defines `SubgroupMmaLoadMatrixOpImpl` and `SubgroupMmaStoreMatrixOpImpl` as external models for `memref::IndexedAccessOpInterface`. The helper `get1DAccessSize` computes the 1-D memory span from `gpu::MMAMatrixType`, leading dimension, and transpose state.

## Control Flow
Each model exposes the accessed memref, indices, accessed shape, and an in-place update hook for memref/index rewrites. Registration occurs through `registerIndexedAccessOpInterfaceExternalModels`, which adds a GPU dialect registry extension.

## Dependencies
Depends on GPU dialect matrix ops, MemRef memory access interfaces, dialect registry extension support, and `RewriterBase` for in-place operand updates.

## Integration Points
This is used by clients that opt into the external models via `DialectRegistry`. It lets memref transformations update `gpu.subgroup_mma_load_matrix` and store variants without hard-coding GPU op knowledge.

## Risks
The accessed shape is intentionally modeled as 1-D. If leading-dimension or transpose semantics change in the GPU dialect, the span calculation can become stale. `hasInboundsIndices` always returns true, so verifier-side guarantees must stay aligned.

## Test/build signals
Tests should exercise interface queries, linearized access size, transpose handling, and memref/index replacement on both load and store MMA ops.
