# Research: sources/llvm-project/mlir/lib/Conversion/ShapeToStandard/ShapeToStandard.cpp

## Purpose
This file implements manual and generated patterns for lowering Shape dialect operations to Arith, SCF, Tensor, and related standard MLIR dialect operations.

## Important APIs/data structures
Key patterns include `AnyOpConversion`, `BinaryOpConversion`, `BroadcastOpConverter`, `ConstShapeOpConverter`, `ConstSizeOpConversion`, `IsBroadcastableOpConverter`, `DimOpConverter`, `GetExtentOpConverter`, `RankOpConverter`, `ReduceOpConverter`, `ShapeEqOpConverter`, `ShapeOfOpConversion`, `SplitAtOpConversion`, and `ToExtentTensorOpConversion`. The public API is `populateShapeToStandardConversionPatterns`.

## Control Flow
The conversions replace shape values with extent tensors and index values. Broadcasting computes rank differences, generates result extent tensors, and uses SCF conditionals. Broadcastability and shape equality use loops and boolean reductions. `shape.reduce` becomes `scf.for` with cloned body operations. Shape-of ranked tensors becomes `tensor.from_elements`; unranked cases use `tensor.generate`.

## Dependencies
The file depends on Shape, Arith, Func, SCF, Tensor, IR mapping, pass infrastructure, dialect conversion, and generated patterns from `ShapeToStandard.cpp.inc`.

## Integration Points
`ConvertShapeToStandardPass` marks Arith, SCF, Tensor, selected Shape ops, Func, and Module legal, then applies the populated patterns. The generated patterns lower some shape constraints into require-style checks.

## Risks
Many lowerings explicitly reject `shape.shape` and `shape.size` error-carrying forms, supporting only extent tensors or error-free types. The viewed source contains a duplicated `rewriter.replaceOpWithNewOp<arith::ConstantIndexOp>(` line in `ConstSizeOpConversion`, which is a direct build risk in this checkout.

## Test/build signals
Tests should cover constants, broadcast, broadcastability, dimension/rank extraction, shape equality, reductions with cloned bodies, split-at negative indices, and unsupported shape-type cases. Compilation is also a key signal because of generated include and the duplicated line noted above.
