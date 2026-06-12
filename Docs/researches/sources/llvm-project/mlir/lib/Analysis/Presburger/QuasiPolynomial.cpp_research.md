# Research: sources/llvm-project/mlir/lib/Analysis/Presburger/QuasiPolynomial.cpp

## Purpose

`QuasiPolynomial.cpp` implements arithmetic and basic canonicalization for `QuasiPolynomial`, a Presburger-space-backed representation of sums of products of affine functions with rational coefficients.

The implementation is compact: it creates constant and general quasipolynomials, supports addition, subtraction, multiplication, division by a rational, zero/constant simplification, term collection, and constant-term extraction.

## Important APIs/data structures

- `QuasiPolynomial` inherits from `PresburgerSpace` configured with `numDomain = numVars`, `numRange = 1`, no symbols, and no locals.
- `coefficients` stores one rational coefficient per term.
- `affine` stores, for each term, a vector of affine factors. Each affine factor is a `SmallVector<Fraction>` with one coefficient per input plus a constant.
- `operator+`, `operator-`, `operator*`, and `operator/` build new quasipolynomials.
- `simplify()` removes zero terms and folds constant affine factors into coefficients.
- `collectTerms()` merges terms with identical affine-factor lists.
- `getConstantTerm()` sums coefficients for terms with no affine factors.

## Control Flow

The general constructor copies coefficients and affine terms, then in debug builds checks that every affine factor has `getNumInputs() + 1` entries. The constant constructor creates one coefficient and one empty affine-factor list.

Addition appends coefficients and affine terms. Subtraction negates the right-hand coefficients and reuses addition. Multiplication forms the Cartesian product of terms: coefficients are multiplied pairwise and affine-factor vectors are concatenated. Division copies the polynomial and divides each coefficient by the supplied nonzero `Fraction`.

`simplify()` iterates all terms. It skips terms with a zero coefficient and terms where any affine factor is the all-zero affine expression. For remaining terms, affine factors with all variable coefficients zero are constants, so their constant value is multiplied into the term coefficient and the factor is omitted. The method returns a new quasipolynomial rather than mutating in place.

`collectTerms()` scans for identical affine-factor vectors already inserted into the output and adds coefficients into the existing slot; otherwise it appends a new term. `getConstantTerm()` accumulates coefficients whose affine-factor list is empty.

## Dependencies

- `QuasiPolynomial.h` declares the representation and public API.
- `Fraction.h` supplies exact rational arithmetic.
- `PresburgerSpace.h` supplies input dimensionality and space identity.
- LLVM range helpers are used for term concatenation and predicates.

## Integration Points

- Presburger counting or generating-function code can use this as the polynomial/quasipolynomial arithmetic layer.
- The inherited `PresburgerSpace` ties the expression to the number of input variables expected by affine factors.
- `Utils.cpp` also provides polynomial helpers over `Fraction`; this class builds a higher-level structured representation around those arithmetic types.

## Risks

- `simplify()` and `collectTerms()` return new objects but are not marked `const`; callers must not assume in-place mutation.
- `collectTerms()` only merges terms whose affine-factor vectors are exactly equal and in the same order; algebraically equivalent products in different factor order are not collected.
- Multiplication can grow term count quadratically.
- Debug-only dimensionality checks mean malformed affine factors may pass in release builds if constructed incorrectly.
- No explicit normalization combines `simplify()` and `collectTerms()` automatically after arithmetic.

## Test/build signals

- Tests should cover constant construction, arithmetic dimension assertions, multiplication term expansion, division by nonzero fractions, zero-term removal, constant-factor folding, exact duplicate term collection, and constant-term extraction.
- Debug builds should exercise constructor assertions for malformed affine factor sizes and division-by-zero assertions.
- Build coverage comes from compiling Presburger analysis components that include `QuasiPolynomial.h`.
