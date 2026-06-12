# Research: sources/llvm-project/mlir/python/mlir/dialects/tensor.py

## Purpose
Customizes Tensor dialect bindings for mixed static/dynamic `empty` construction and generate regions.

## Important APIs/Data Structures
Replacement `EmptyOp`, helper `empty`, and region helper `generate`.

## Control Flow
Splits integer sizes into static dimensions and value sizes into dynamic operands, builds a `RankedTensorType`, constructs generated `EmptyOp`, and wraps `GenerateOp` with `region_op`.

## Dependencies
Generated Tensor ops, MLIR IR classes, ODS registration/result helpers, and `region_op`.

## Integration Points
Used by Python builders needing tensor allocation-like values or tensor generation bodies.

## Risks
Every non-int size is treated as dynamic; generate terminator assumes a yielded first callback argument.

## Test/Build Signals
All-static and mixed dynamic empty ops, encoding handling, and tensor.generate region/yield checks.
