# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/ExtractAddressComputations.cpp

## Purpose
This file provides patterns that move non-zero address computations out of memory access operations and into `memref.subview` bases. The resulting load/store-like operation uses all-zero indices into a view whose offset encodes the original access.

## Important APIs/data structures
The central template is `LoadStoreLikeOpRewriter`, parameterized by source extraction, operation rebuilding, and view-size computation callbacks. It supports `memref::LoadOp`, `memref::StoreOp`, `nvgpu::LdMatrixOp`, `vector::TransferReadOp`, and `vector::TransferWriteOp`. Helpers rebuild each operation while preserving relevant attributes and operands.

## Control Flow
Each pattern retrieves a memref source, skips rank-zero accesses, skips accesses whose indices are all zero, computes a subview with offsets equal to original indices and unit strides, and rebuilds the original operation with zero indices against the subview. Scalar load/store use size one per dimension; vector transfers and NVGPU ldmatrix use generic sizes derived from extracted source sizes minus starting indices.

## Dependencies
The file depends on Affine, Arith, MemRef, NVGPU, Vector, static value utilities, pattern matching, and `llvm::Repeated`. The generic size path uses `memref.extract_strided_metadata` plus affine subtraction.

## Integration Points
The public hook is `memref::populateExtractAddressComputationsPatterns`. It is useful before transformations that want address arithmetic represented as view creation rather than per-op indices. The NVGPU dependency exists because `nvgpu.ldmatrix` participates in the same indexed-access normalization.

## Risks
The generic view-size computation assumes source dimensions minus indices are sufficient for the operation being rebuilt. Transfer operations are only handled when their base is a memref. Rewriting may introduce subviews that later passes must fold or lower; without cleanup, IR can become more verbose.

## Test/build signals
Tests should verify memref load/store, vector transfer read/write, and NVGPU ldmatrix cases, including all-zero no-op cases and rank-zero no-op cases. Build signals include linking MemRef transforms with NVGPU and Vector dialect IR.
