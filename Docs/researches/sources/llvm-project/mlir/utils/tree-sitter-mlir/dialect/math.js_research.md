# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/dialect/math.js

## Purpose
This module defines tree-sitter parsing rules for MLIR math dialect operations.

## Important APIs/Data Structures
Exports `math_dialect`, a `choice` grouping unary floating math ops with optional fastmath, unary integer math ops, binary floating math ops, `math.ipowi`, and ternary `math.fma`.

## Control Flow
Literal operation names select a grouped sequence that captures operands, optional fastmath attributes, optional attribute dictionaries, and type annotations.

## Dependencies
Uses common grammar rules for `value_use`, `fastmath_attr`, attributes, and `_type_annotation`.

## Integration Points
Imported by `grammar.js` and included in `custom_operation`.

## Risks
The grouped syntax assumes all listed ops share the modeled assembly form. New math ops or changed fastmath syntax require manual updates.

## Test/Build Signals
Tree-sitter corpus tests should include unary, binary, integer, and ternary math ops, with and without fastmath.
