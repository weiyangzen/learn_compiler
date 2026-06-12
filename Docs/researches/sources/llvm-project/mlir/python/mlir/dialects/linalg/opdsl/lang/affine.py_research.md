# Research: sources/llvm-project/mlir/python/mlir/dialects/linalg/opdsl/lang/affine.py

## Purpose
Defines symbolic affine expression objects for OpDSL dimensions, symbols, and maps.

## Important APIs/Data Structures
`AffineBuildState`, `AffineExprDef`, `AffineConstantExpr`, `AffineBinaryExprDef`, `DimDef`, `SymbolDef`, expandos `D` and `S`.

## Control Flow
Python operator overloads build a lazy AST; `build` recursively creates MLIR affine expressions while `AffineBuildState` assigns stable dim/symbol positions.

## Dependencies
MLIR Python affine IR classes via `.....ir` and typing utilities.

## Integration Points
Used by tensor shapes, indexing maps, domains, and index attributes in comprehension/config generation.

## Risks
Dim/symbol uniquing is process-global; `/` maps to affine ceildiv rather than Python numeric division.

## Test/Build Signals
Build expressions for dims/symbols/constants and verify dim/symbol numbering and disallowed-new-name errors.
