# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/Fusion.cpp

## Purpose
This file implements tensor producer fusion utilities for Linalg operations. It finds a producer of a tensor consumed through `tensor.extract_slice`, clones a tiled version of the producer near the consumer, and rewrites the consumer operand to use the fused producer result.

## Important APIs/data structures
The public entry points are `mlir::linalg::fuseProducerOfTensor(OpBuilder &, OpOperand &)` and `mlir::linalg::fuseProducerOfTensor(OpBuilder &, OpResult, OpOperand &)`, both returning `FailureOr<FusionInfo>`.

`ShapeDimension` records the operand and dimension defining a loop range. Helpers include `getShapeDefiningLoopRange`, `getTiledOperands`, `fuse` overloads for cloning tiled producers, `getRangeFromOperandShape`, and `getProducerOfTensor`.

## Control Flow
Producer discovery walks backward from the consumer tensor through `tensor.extract_slice` sources and `scf.for` iter_args until it finds a Linalg op result. Fusion requires the consumer operand itself to be an `extract_slice` and the producer to be in a different block. The code computes fused loop ranges by matching the producer result indexing map to slice ranges. It clones the producer with tiled operand shapes via `makeTiledShapes`, adjusts `linalg.index` operations with `offsetIndices`, and replaces the consumer operand with the fused result. Rank-reducing slices are handled by dropping unit dims, and a `tensor.cast` is inserted if canonicalization has not yet aligned types.

## Dependencies
The file depends on Linalg IR and utilities, memref and tensor dialects, tensor utilities, affine maps/expressions, dominance support, debug infrastructure, and LLVM small vectors/bit vectors.

## Integration Points
These utilities are used by tiling-and-fusion workflows where a consumer operates on tensor slices. They provide a lower-level API rather than a standalone pass in this file, returning both original and fused producer in `FusionInfo` for callers to manage cleanup or further transformations.

## Risks
The fusion path assumes slice/subview-like operands define loop ranges and uses `llvm_unreachable` if range extraction is attempted from unsupported producers. It refuses same-block producer/consumer cases, leaving those to other fusion paths. Temporary casts may be introduced when canonicalization has not run. Producer discovery through loops is intentionally narrow.

## Test/build signals
Tests should cover fusion through `tensor.extract_slice`, producers reached through `scf.for` iter_args, rank-reducing slices, type casts for compatible but unequal tensor types, and non-fusable direct operands. Debug builds can expose unreachable paths if unsupported shape producers slip past preconditions.
