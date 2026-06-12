# Research: sources/llvm-project/mlir/lib/Analysis/Presburger/Utils.cpp

## Purpose

`Utils.cpp` implements shared Presburger utility routines for division representation recovery, local-variable merging, floor-division bounds, coefficient normalization, vector conversion, fraction arithmetic helpers, and `DivisionRepr` operations.

The file centralizes the low-level arithmetic conventions used by `IntegerRelation`, `PresburgerRelation`, `PWMAFunction`, and `Simplex`.

## Important APIs/data structures

- `computeSingleVarRepr()` detects whether a variable can be represented as an affine floor division from inequality pairs or an equality.
- `MaybeLocalRepr` records whether a local representation came from inequalities, an equality, or could not be found.
- `mergeLocalVars()` merges local variables between two compatible relations and invokes a callback to merge duplicate divisions.
- `getDivUpperBound()` and `getDivLowerBound()` produce the two inequalities for `q = floor(dividend / divisor)`.
- `gcdRange()`, `normalizeRange()`, `normalizeDiv()`, and internal `normalizeDivisionByGCD()` normalize coefficients and denominators.
- `getNegatedCoeffs()` and `getComplementIneq()` build signed/complemented constraints.
- `DivisionRepr` stores dividend rows and denominators for local floor divisions and provides `divValuesAt()`, `removeDuplicateDivs()`, `normalizeDivs()`, and insertion/printing helpers.
- `getDynamicAPIntVec()`, `getInt64Vec()`, `dotProduct()`, `multiplyPolynomials()`, and `isRangeZero()` are arithmetic convenience helpers.

## Control Flow

Division recovery from inequality pairs first obtains upper/lower bound indices for the candidate variable. `getDivRepr()` checks that the non-constant coefficients are opposites, extracts the divisor, derives the lower tightening constant `c`, validates `0 <= c <= divisor - 1`, fills the dividend, and normalizes by GCD. Equality-based recovery extracts the variable coefficient as the denominator, flips signs as needed, fills the dividend, and normalizes.

`computeSingleVarRepr()` tries all upper/lower bound pairs first, then equalities. It rejects candidate dividends that depend on variables whose explicit representation has not already been found, avoiding circular dependencies.

`mergeLocalVars()` appends `relB` locals to `relA`, inserts `relA` locals into `relB`, computes division representations for both, copies `relB` division data into the merged representation, then removes duplicates using the caller-supplied merge callback to update relation storage.

`DivisionRepr::divValuesAt()` repeatedly scans unresolved divisions and evaluates any division whose dependent divisions are already known. `removeDuplicateDivs()` normalizes divisions, compares denominators and dividend rows, calls the merge callback, and if accepted removes the duplicate row/column and denominator.

Polynomial helpers operate directly on `Fraction` arrays: `dotProduct()` multiplies pairwise, and `multiplyPolynomials()` computes convolution with safe zero padding.

## Dependencies

- `Utils.h` declares public utility types and functions.
- `IntegerRelation` provides bounds, inequalities, equalities, local representations, and variable insertion.
- `PresburgerSpace` supplies variable-kind layout through relation APIs.
- LLVM `DynamicAPInt`, `SmallBitVector`, functional extras, and raw streams are used throughout.
- Exact fraction arithmetic comes from Presburger `Fraction`.

## Integration Points

- `PresburgerRelation::getSetDifference()` depends on local division representations and division-bound helpers.
- `PWMAFunction` uses `DivisionRepr`, duplicate division removal, and division bounds when converting functions to relations or comparing lexicographically.
- `Simplex` uses coefficient complements, normalization, and division insertion support in cut generation and symbolic lexopt.
- `IntegerRelation` local-representation logic relies on `computeSingleVarRepr()` and `mergeLocalVars()`.

## Risks

- Division representation recovery depends on exact constraint shape. Equivalent but differently normalized constraints may not be detected.
- `computeSingleVarRepr()` is order-sensitive because it refuses dividends depending on variables without prior representations.
- `DivisionRepr::divValuesAt()` may leave optionals unresolved for cyclic dependencies; callers that dereference without checking rely on acyclic complete representations.
- Duplicate division removal only recognizes normalized identical dividend rows and denominators; TODOs note missing support for constant-shift equivalence and better dependency ordering.
- Conversion to `int64_t` can truncate or fail semantically if `DynamicAPInt` values exceed the expected range.

## Test/build signals

- Tests should cover floor-division recovery from loose/tight inequality pairs, equality recovery with positive and negative coefficients, circular dependency rejection, local merging with duplicate divisions, and division value evaluation with dependent divisions.
- Arithmetic tests should cover complement inequality construction, GCD normalization, polynomial convolution, and fraction dot products.
- Presburger subtraction, PWMA equality, and symbolic lexopt tests indirectly validate this utility layer.
- Assertion builds catch invalid divisor signs, invalid variable positions, dividend size mismatches, and incompatible relation spaces.
