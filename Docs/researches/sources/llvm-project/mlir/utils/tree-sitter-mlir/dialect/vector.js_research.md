# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/dialect/vector.js

## Purpose
This module defines tree-sitter parsing rules for selected MLIR vector dialect operations.

## Important APIs/Data Structures
Exports `vector_dialect`, a right-precedence choice covering bitcast/broadcast/shape/type casts, masks, extract/load/scalable extract, fma, flat_transpose, insert/scalable insert/shuffle/store, insert_strided_slice, matrix_multiply, print/splat, transfer_read/write, and yield.

## Control Flow
Rules parse operation-specific operand lists, dense index lists, optional masks, optional attributes, and return annotations. Related operations with shared syntax are grouped in single patterns.

## Dependencies
Uses common rules for value uses, dense index lists, attributes, type annotations, function type annotations, and value/type lists.

## Integration Points
Imported by `grammar.js` under `custom_operation`.

## Risks
Several vector operations have nuanced assembly formats; grouping may accept invalid combinations or reject valid specialized forms. Transfer read/write mask and padding handling is simplified.

## Test/Build Signals
Tree-sitter tests should cover transfer ops, vector load/store, masks, insertion/extraction, matrix multiply, and yield.
