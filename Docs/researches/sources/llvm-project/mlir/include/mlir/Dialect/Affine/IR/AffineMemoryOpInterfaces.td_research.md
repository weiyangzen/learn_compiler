# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/IR/AffineMemoryOpInterfaces.td

## Purpose
Defines TableGen operation interfaces for affine memory reads, writes, and memref-to-affine-map access queries.

## Important APIs/data structures
`AffineReadOpInterface` exposes `getMemRef`, `getMemRefType`, `getMapOperands`, `getAffineMap`, and `getValue`. `AffineWriteOpInterface` exposes analogous write APIs plus `getValueToStore`. `AffineMapAccessInterface` maps a memref operand to its `AffineMapAttr`.

## Control flow
Default implementations derive operands and attributes from conventional affine op layouts. Implementing ops can override generated methods when operand structure differs.

## Dependencies
Includes `mlir/IR/OpBase.td`; generated code uses MLIR `Value`, `MemRefType`, `Operation::operand_range`, `NamedAttribute`, and LLVM casting/drop helpers.

## Integration points
Affine load/store/vector ops and DMA/prefetch-style ops use these interfaces to support generic affine memory analysis, normalization, and alias-folding transforms.

## Risks
Default operand offsets assume read memref at operand 0 and write value/memref at operands 0/1. A TableGen typo uses `methodName` where `methodBody` is expected in the write `getAffineMap` method, so generation behavior should be watched.

## Test/build signals
TableGen interface generation must succeed. Interface tests should call default methods on affine load/store and custom overrides on ops with nonstandard operand layouts.
