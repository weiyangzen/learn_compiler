# Research: sources/llvm-project/mlir/include/mlir/Analysis/Presburger/LinearTransform.h

## Purpose
`LinearTransform.h` declares a small wrapper for integer linear transforms and their application to Presburger relations. It is used to transform constraint vectors and derive column-echelon forms.

## Important APIs/Data Structures
`LinearTransform` stores an `IntMatrix`. It can be constructed from an rvalue or const matrix. `makeTransformToColumnEchelon` returns both the number of non-zero columns in `M*T` and the transform `T` that puts a matrix into column echelon form.

`applyTo` transforms every constraint vector in an `IntegerRelation`. `preMultiplyWithRow` treats an input vector as a row and returns `vT`; `postMultiplyWithColumn` treats input as a column and returns `Tv`.

## Control Flow
The primary flow is to construct or compute a transform, then apply it to either raw vectors or a whole relation. Column-echelon transform computation derives a matrix with pivots moving strictly downward by column and zero columns at the end.

## Dependencies
The header depends on `IntegerRelation.h`, `Matrix.h`, and LLVM `SmallVector`. It uses `DynamicAPInt` through Presburger matrix APIs.

## Integration Points
Linear transforms integrate with relation simplification, normal-form calculations, basis changes, and algorithms that need a canonical or echelonized column structure before eliminating or analyzing variables.

## Risks
Matrix dimensions must line up with row/column vector lengths and relation constraint widths; mistakes are likely assertion failures in matrix routines. Transform application changes constraint coordinates, so callers must keep space interpretation synchronized. The header exposes no validity checks beyond the underlying matrix operations.

## Test/Build Signals
Tests should cover identity transforms, simple column-echelon transforms, applying transforms to equality and inequality constraints, vector pre/post multiplication dimension checks, and behavior with zero columns. Build signals come from changes to `IntMatrix` multiplication or `IntegerRelation` constraint-vector layout.
