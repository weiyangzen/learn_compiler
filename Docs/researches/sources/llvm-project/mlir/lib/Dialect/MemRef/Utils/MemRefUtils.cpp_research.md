# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Utils/MemRefUtils.cpp

## Purpose
This file implements shared utilities for MemRef transformations. It covers contiguous-layout checks, linearized offset and size computation, dead alloc/store erasure, suffix-product stride construction, alias/view skipping, and source-index resolution for shape/view operations.

## Important APIs/data structures
Key APIs include `isStaticShapeAndContiguousRowMajor`, two overloads of `getLinearizedMemRefOffsetAndSize`, `eraseDeadAllocAndStores`, `computeSuffixProductIRBlock`, `skipFullyAliasingOperations`, `skipViewLikeOps`, `resolveSourceIndicesExpandShape`, `resolveSourceIndicesCollapseShape`, and `resolveSourceIndicesRankReducingSubview`. The central data return type is `LinearizedMemRefInfo`.

## Control Flow
Linearization builds affine expressions for sum-of-index-times-stride, scales offsets and extents by source/destination bit widths, computes a max of stride-size products for flat size, and records intra-vector offset. Dead allocation erasure walks a parent op, finds alloc/alloca results that are never read through direct or recursive view-like uses, and erases stores/views plus the allocation. Index resolution maps expanded-shape indices through affine linearization and collapse-shape indices through affine delinearization, with special handling for unknown in-bounds status and scalar collapse cases.

## Dependencies
The file depends on MemRefUtils declarations, Affine IR, Arith utilities, MemRef IR, ViewLikeInterface, and LLVM STL extras. It creates affine linearize/delinearize operations and composed affine applies.

## Integration Points
Flattening, alias folding, and other MemRef transforms call these utilities to share the same linearization and index-mapping semantics. `skipFullyAliasingOperations` and `skipViewLikeOps` are useful for alias analysis and cleanup transforms.

## Risks
Bit-width scaling assumes `dstBits / srcBits` is meaningful and uses floor/ceil division based on caller choice. Dead alloc erasure treats terminators as escapes and relies on memory-effect modeling to classify reads. Collapse-shape index resolution must drop an outer bound when starts may be out of bounds to remain sound.

## Test/build signals
Tests should cover static contiguous checks, dynamic affine linearization, non-byte-equivalent source/destination bit widths, dead alloc/store erasure through view-like ops, expand/collapse index resolution, scalar collapse, and rank-reducing subview index reconstruction. Build coverage comes from `MLIRMemRefUtils`.
