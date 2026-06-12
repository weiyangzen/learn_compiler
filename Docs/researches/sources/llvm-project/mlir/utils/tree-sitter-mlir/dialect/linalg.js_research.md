# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/dialect/linalg.js

## Purpose
This module contributes linalg dialect operation rules to the MLIR tree-sitter grammar.

## Important APIs/Data Structures
It exports `linalg_dialect`, covering named structured ops such as matmul, convolution, pooling, copy/fill, generic/map/reduce/broadcast, index, and yield. Common fields include `arguments`, `ins`, `outs`, `body`, `attributes`, `dimension`, `results`, and `return`.

## Control Flow
The rule uses choices over large op-name sets, then parses operand lists, optional attributes, optional regions, and return/type annotations according to operation family.

## Dependencies
Depends on shared rules for value lists, regions, dense index lists, attributes, function/type annotations, and common MLIR operation structure.

## Integration Points
Required by `grammar.js` and included in `custom_operation`, enabling parsing of common tensor/linalg IR bodies.

## Risks
The op-name list is manually maintained and can lag generated or renamed Linalg ops. Shared family grammar may accept syntax that is valid for one op but not another.

## Test/Build Signals
`tree-sitter generate` validates the grammar. Linalg-specific corpus tests are needed to cover the many operation families; none are in the listed file set.
