# Research: sources/llvm-project/mlir/include/mlir/Dialect/Arith/Utils/Utils.h

## Purpose
This header declares general Arith utility functions used by transformations and shape/index logic. It is not a pass interface; it provides reusable builders, constant materialization helpers, type conversion helpers, and shape inference helpers.

## Important APIs/Data Structures
Important APIs include `inferExpandShapeOutputShape`, `matchConstantIndex`, `getPositionsOfShapeOne`, `getValueOrCreateConstantIntOp`, `getValueOrCreateConstantIndexOp`, `getValueOrCreateCastToIndexLike`, `convertScalarToDtype`, `createScalarOrSplatConstant`, `getType`, and `arith::createProduct`. `ArithBuilder` and `ArithIndexingBuilder` wrap common arithmetic op construction with optional overflow flags.

## Control Flow
Utilities are called from rewrite patterns and transform implementations. They either inspect `OpFoldResult`/shape metadata, create constants or casts on demand, or build arithmetic expressions through an `OpBuilder` at a given location.

## Dependencies
The header includes `mlir/Dialect/Arith/IR/Arith.h`, matchers, pattern matching, values, and LLVM `ArrayRef`. It depends on Arith op classes and attributes to construct constants and arithmetic operations.

## Integration Points
The utilities are shared by tensor/memref shape expansion, index calculations, pattern rewrites, and type-conversion logic. `ArithIndexingBuilder` is tailored for tensor/memref indexing calculations using `nsw` overflow assumptions.

## Risks
Several helpers only support integer attributes for `OpFoldResult` conversion. `convertScalarToDtype` may return the original operand after warning, which can defer type errors downstream. Indexing overflow assumptions must remain valid for generated shape/index calculations.

## Test/Build Signals
Tests should cover scalar and splat constant creation, `OpFoldResult` materialization, index-like casts, expand-shape inference, product construction on empty and non-empty value ranges, and parse mapping for float type names.
