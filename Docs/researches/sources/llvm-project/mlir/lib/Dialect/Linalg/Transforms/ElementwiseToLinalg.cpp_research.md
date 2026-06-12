# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/ElementwiseToLinalg.cpp

## Purpose
This file implements conversion of generic elementwise-mappable tensor operations into `linalg.generic` operations. It targets operations with `OpTrait::hasElementwiseMappableTraits`, at least one ranked tensor operand, and only ranked tensor or scalar-like operands. The resulting `linalg.generic` has parallel iterators, identity maps for tensor operands/results, empty maps for scalar operands, and a region that recreates the original scalar operation on element values.

## Important APIs/data structures
The central pattern is `ConvertAnyElementwiseMappableOpOnRankedTensors`, a `RewritePattern` that matches any operation. Helper `isScalarLike` recognizes integer, float, index, and complex scalar types. `isElementwiseMappableOpOnRankedTensors` encodes legality for the conversion target. `getOrCreateOperandsMatchingResultTypes` chooses destination tensors, preferring an operand with exactly the result type and otherwise building `tensor::EmptyOp` from the first operand shape.

The exported entry point is `mlir::linalg::populateElementwiseToLinalgConversionPatterns`. The pass class `ConvertElementwiseToLinalgPass` builds a `ConversionTarget` and marks remaining elementwise-mappable ranked tensor ops illegal.

## Control Flow
The rewrite first rejects non-elementwise or unsupported operand types. It determines rank from result zero, builds scalar and identity indexing maps, records which operands are scalar-like, and appends maps for all operands and results. It then constructs output tensors, creates a `linalg::GenericOp`, and builds a body that creates the original operation name with element operands and element result types, yielding the scalar results.

The pass uses `applyPartialConversion`: unknown ops are dynamically legal only if they do not satisfy the source predicate, so matching elementwise ops must be rewritten or the pass fails.

## Dependencies
The file depends on Linalg IR and transform utilities, tensor empty construction through Linalg utilities, dialect conversion infrastructure, affine maps, and LLVM helper algorithms. It includes pass definitions from `mlir/Dialect/Linalg/Passes.h.inc`.

## Integration Points
This conversion is a front-end normalization step for later Linalg transformations, especially elementwise fusion, tiling, vectorization, and generic canonicalization. It exposes non-Linalg elementwise tensor ops as destination-style `linalg.generic` operations with explicit outputs.

## Risks
The code assumes result zero is a ranked tensor and that all tensor operands/results share compatible shape by virtue of the elementwise-mappable trait. Destination selection reuses an existing operand with identical type, which is convenient but may preserve unwanted dependencies until cleanup patterns run. Newly created scalar operations copy all attributes from the original op, so attributes must be valid on the scalar form.

## Test/build signals
Useful tests should run the conversion pass on mixed scalar/tensor elementwise ops, multi-result elementwise ops, scalar operands with rank-zero maps, and cases where no operand has the exact result type. Build failures would typically appear as pass registration or dialect conversion issues; verifier failures would indicate malformed indexing maps, result types, or `linalg.generic` regions.
