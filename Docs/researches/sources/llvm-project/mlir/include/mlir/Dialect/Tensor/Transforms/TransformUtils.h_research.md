# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/Transforms/TransformUtils.h

## Purpose
This header declares lower-level Tensor transform utilities used by passes and transform dialect operations. Its main focus is materializing complex slice/reshape rewrites that are too detailed for simple pattern population entry points.

## Important APIs and Data Structures
`ExtractSliceFromCollapseHelper` encapsulates state for producing a slice from the result of `tensor.collapse_shape` by instead slicing the original source tensor. It stores the collapse op, materialized input/output shapes, slice ranges, bitvectors for linearized and sliced dimensions, and loop iteration sizes. Public APIs include two `create` overloads, `getIterationSpaceSizes`, and `emitLoopNestBody`. The free function `simplifyCollapseShapeWithRankReducingExtractSlice` rewrites certain `tensor.collapse_shape` operations by inserting a rank-reducing `tensor.extract_slice`.

## Control Flow
The helper follows a staged protocol: `create` materializes shape data and validates that the slice is not rank-reducing, the caller builds a loop nest using `getIterationSpaceSizes`, and `emitLoopNestBody` emits inverse index computations plus a source tile and insertion ranges for each loop point. The simplification helper is called by a rewriter and returns the replacement operation on success.

## Dependencies
The header includes `mlir/Dialect/Tensor/IR/Tensor.h` and `mlir/IR/PatternMatch.h`. The documented algorithm depends conceptually on affine index linearization/delinearization, tensor subset ops, reassociation indices, `Range`, `OpFoldResult`, `Value`, `RewriterBase`, and `FailureOr`.

## Integration Points
These utilities integrate with Tensor reshape canonicalization, test transform passes, and any pass that needs to move `extract_slice` across `collapse_shape`. They support transformations that cannot be represented as a single direct slice because collapsed dimensions require reconstructing multi-indices.

## Risks
The loop-nest protocol is easy to misuse: the caller must build destination tensors, loops, and insertions consistently with the helper's returned sizes and ranges. Rank-reducing cases are explicitly rejected in parts of the API. Dynamic shape materialization and inverse indexing errors can produce invalid slices or change element ordering.

## Test and Build Signals
Build signals include successful compilation of Tensor transform utilities and users. Test signals should cover static and dynamic collapse shapes, linearized and non-linearized dimensions, unsupported rank-reducing slices, and result equivalence for generated loop nests.
