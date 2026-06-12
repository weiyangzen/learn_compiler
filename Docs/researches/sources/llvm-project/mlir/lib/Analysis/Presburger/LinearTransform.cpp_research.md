# Research: sources/llvm-project/mlir/lib/Analysis/Presburger/LinearTransform.cpp

## Purpose
This file implements `LinearTransform`, a small wrapper around an integer matrix used to transform Presburger relations. Its main role in this subset is constructing a unimodular transform that puts a matrix into column echelon form and applying that transform to relation constraints.

## Important APIs/data structures
- `LinearTransform` owns an `IntMatrix matrix`.
- Constructors accept either an rvalue or const reference `IntMatrix`.
- `LinearTransform::makeTransformToColumnEchelon` returns the rank-like prefix length and a transform derived from Hermite normal form.
- `LinearTransform::applyTo` rewrites every equality and inequality row of an `IntegerRelation` by premultiplying the non-constant coefficients with the transform and preserving the constant term.

## Control Flow
`makeTransformToColumnEchelon` computes Hermite normal form for the input matrix. It scans columns from the start until it finds a zero column; because the Hermite result is in column echelon form, that position marks the end of the non-zero prefix. It returns that prefix length and the unimodular transform matrix produced by the Hermite computation.

`applyTo` creates a new relation in the same space, iterates equalities and inequalities, drops the constant column, applies `preMultiplyWithRow`, appends the original constant, and inserts the rewritten constraint into the result.

## Dependencies
The file depends on `LinearTransform.h`, `IntegerRelation.h`, and `Matrix.h`. It relies on `IntMatrix::computeHermiteNormalForm`, matrix row premultiplication inherited by `LinearTransform`, and relation APIs for reading and adding constraints.

## Integration Points
`IntegerRelation::findIntegerSample` uses `makeTransformToColumnEchelon` to separate bounded and unbounded directions before sampling unbounded sets. Any Presburger code that needs to apply a linear change of basis to a relation can use `applyTo`.

## Risks
- The zero-column scan assumes Hermite normal form has the documented column echelon property.
- `applyTo` preserves the relation space shape; callers must ensure the matrix dimension matches the number of non-constant relation variables.
- The transform only rewrites coefficients; it does not alter identifiers or variable kinds.

## Test/build signals
This file is part of `MLIRPresburger`. Tests should verify Hermite-derived transforms on matrices with full rank and rank deficiency, correct prefix length detection, equality and inequality rewriting with constants preserved, and integration with unbounded integer sampling in `IntegerRelation`.
