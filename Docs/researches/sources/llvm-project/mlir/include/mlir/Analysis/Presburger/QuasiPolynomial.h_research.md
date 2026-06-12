# Research: sources/llvm-project/mlir/include/mlir/Analysis/Presburger/QuasiPolynomial.h

## Purpose
`QuasiPolynomial.h` declares a quasipolynomial representation used by Barvinok counting code. It models single-valued functions over parameters as sums of rational coefficients times products of floored affine functionals.

## Important APIs/Data Structures
`QuasiPolynomial` inherits from `PresburgerSpace`. It stores `coefficients` as `SmallVector<Fraction>` and `affine` as a nested vector of affine function coefficient vectors. Constructors build a quasipolynomial from a variable count and optional term data, or from a constant.

Public APIs include `getNumInputs`, coefficient and affine accessors, arithmetic operators `+`, `-`, `*`, division by `Fraction`, `simplify`, `collectTerms`, and `getConstantTerm`.

## Control Flow
Arithmetic combines term lists according to quasipolynomial algebra. Simplification removes zero-valued terms and folds constant affine factors into coefficients. Term collection groups structurally like terms. The space inherited from `PresburgerSpace` tracks the number of inputs to the affine functionals.

## Dependencies
The header depends on `Fraction.h` and `PresburgerSpace.h`. It is used by Barvinok helpers for rational-function coefficient extraction and finite term-count computation.

## Integration Points
`computeNumTerms` and `getCoefficientInRationalFunction` return `QuasiPolynomial` values when transforming generating functions into parameterized counts. The class sits between rational arithmetic and Presburger space metadata.

## Risks
Because it inherits from `PresburgerSpace`, users must understand that the polynomial's variable count is encoded through space counts rather than a standalone field. Structural equality/grouping of affine factors depends on canonical term representation. The header does not expose evaluation, so downstream users need implementation support or separate interpretation. Unicode mathematical notation in comments is documentation-only but the file itself otherwise follows standard C++ APIs.

## Test/Build Signals
Tests should cover constant construction, arithmetic with matching variable counts, simplification of zero and constant affine factors, collection of like terms, division by fractions, and constant-term extraction. Build signals include changes in `Fraction` operators or `PresburgerSpace` constructor/access patterns.
