# Research: sources/llvm-project/mlir/lib/Dialect/Shape/IR/ShapeCanonicalization.td

## Purpose
This TableGen file defines declarative canonicalization patterns for the Shape dialect. It complements the handwritten C++ patterns in `Shape.cpp` by expressing simple DAG rewrites that can be generated into `ShapeCanonicalization.inc`.

## Important APIs/data structures
The file includes `PatternBase.td`, Shape ops, and Tensor ops. It defines constraints used by patterns: `AllInputShapesEq` checks that an operand range is all equal, `HasSingleElement` checks single-operand ranges, `HasStaticShape` checks that the result type is a statically shaped `ShapedType`, and `IsTensorType` restricts a match to tensor operands. `TakeFront` is a `NativeCodeCall` helper that extracts the first index from a range.

The patterns are `AssumingAllOneOp`, `CstrBroadcastableEqOps`, `CstrEqEqOps`, `IndexToSizeToIndexCanonicalization`, `SizeToIndexToSizeCanonicalization`, `TensorCastConstShape`, and `ExtractFromShapeOfExtentTensor`.

## Control Flow
There is no runtime control flow; TableGen expands each `Pat` into generated rewrite classes. The generated include is pulled into `Shape.cpp` inside an anonymous namespace and registered selectively by C++ methods such as `AssumingAllOp::getCanonicalizationPatterns`, `ConstShapeOp::getCanonicalizationPatterns`, `IndexToSizeOp::getCanonicalizationPatterns`, `SizeToIndexOp::getCanonicalizationPatterns`, and `ShapeOfOp::getCanonicalizationPatterns`.

## Dependencies
The patterns depend on the Shape and Tensor dialect TableGen operation names. `ExtractFromShapeOfExtentTensor` intentionally uses `tensor.dim` for tensor operands and avoids a MemRef dependency, as documented in the file.

## Integration Points
The generated canonicalizations are used by greedy pattern rewriting and by dialect canonicalization pipelines. They simplify redundant size/index casts, fold true shape constraints when operands are equal, remove a one-input `shape.assuming_all`, push `tensor.cast` into `shape.const_shape`, and lower `tensor.extract(shape.shape_of(%tensor), idx)` to `tensor.dim`.

## Risks
The native predicates are embedded C++ strings and rely on the matched values having the expected types. `TensorCastConstShape` changes the type of the rebuilt constant shape to the destination tensor type, so it must only fire for static shape casts. The extract rewrite only covers tensors; adding memref support here would create a new dialect dependency and is explicitly avoided.

## Test/build signals
Build validation depends on TableGen successfully generating `ShapeCanonicalization.inc`. Behavioral tests should run canonicalization on representative shape IR and confirm the generated rewrites fire only under the stated predicates, especially tensor-only `shape_of` extraction and cast folding for statically shaped constants.
