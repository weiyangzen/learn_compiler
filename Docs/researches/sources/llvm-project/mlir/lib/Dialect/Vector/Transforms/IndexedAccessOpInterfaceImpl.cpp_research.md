# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/IndexedAccessOpInterfaceImpl.cpp

## Purpose
This file attaches `memref::IndexedAccessOpInterface` external models to Vector load/store-like operations that have memref base plus index operands. The goal is to let generic memref passes rewrite base/index pairs for vector memory ops.

## Important APIs/data structures
- `hasMemrefSemantics` filters tensor-like uses out by requiring a `MemRefType` base.
- `supportsRankZeroVectorAccess` is true for `vector.load` and `vector.store`, but not masked/expand/compress variants.
- `getNumLeadingUnitDims`, `getAccessedVectorShape`, and `dropLeadingDims` manage redundant leading unit vector dimensions.
- `VectorLoadStoreLikeOpImpl<LoadStoreOp>` implements `getAccessedMemref`, `getIndices`, `getAccessedShape`, `updateMemrefAndIndices`, and `hasInboundsIndices`.
- `attachLoadStoreLike` attaches the model to `LoadOp`, `StoreOp`, `MaskedLoadOp`, `MaskedStoreOp`, `ExpandLoadOp`, and `CompressStoreOp`.

## Control Flow
The update path first handles the simple case where the new index count can preserve the vector rank. If an alias rewrite drops leading unit dimensions, the model shape-casts vector operands to lower rank, clones result-producing ops with a reduced result type and casts back, or mutates store-like ops in place.

## Dependencies
It depends on MemRef memory access interfaces, Vector IR, dialect registry support, `IRMapping`, and pattern rewriting.

## Integration Points
The file integrates Vector memory ops with generic indexed access rewrites. It deliberately leaves transfer ops to `VectorTransferOpInterface` machinery and excludes gather/scatter because their index-vector contract does not match rank-matched memref indices.

## Risks
The code assumes only redundant leading static unit dimensions are dropped when index rank shrinks. Incorrect index counts or scalable leading dimensions would break assertions or produce invalid shape casts. `hasInboundsIndices` always returns false, so consumers cannot rely on this interface for in-bounds optimization yet.

## Test/build signals
Tests should verify base/index rewrite behavior for vector load/store-like ops, including rank reduction through leading unit dims. Build success requires MemRef interface definitions and Vector op classes.
