# Research: sources/llvm-project/mlir/unittests/Analysis/Presburger/Utils.h

## Purpose
This header provides shared assertion and construction helpers for Presburger unit tests. It builds integer and fractional matrices, compares matrix and representation data, checks generating-function and quasi-polynomial representations, and validates computed volume overapproximations.

## Important APIs/Data Structures
Key helpers include `makeIntMatrix`, `makeFracMatrix`, `EXPECT_EQ_INT_MATRIX`, `EXPECT_EQ_FRAC_MATRIX`, `EXPECT_EQ_REPR_GENERATINGFUNCTION`, `EXPECT_EQ_REPR_QUASIPOLYNOMIAL`, `infinityOrUInt64LE`, and `expectComputedVolumeIsValidOverapprox`. Data structures include `IntMatrix`, `FracMatrix`, `Fraction`, `DynamicAPInt`, `detail::GeneratingFunction`, `detail::ParamPoint`, `detail::Point`, and `QuasiPolynomial`.

## Control Flow
Matrix constructors allocate a matrix and copy nested initializer data after asserting shape. Equality helpers compare dimensions first, then element values. Representation helpers walk nested coefficient, numerator, denominator, and affine-factor vectors. Volume helpers treat `std::nullopt` as positive infinity and assert the computed value lies between the true volume and an accepted bound.

## Dependencies
The header depends on Presburger generating functions, integer relations, matrices, quasi-polynomials, gtest, and optional values. It uses `llvm::dynamicAPIntFromInt64` and optional transformation helpers.

## Integration Points
This is a local test support header used by matrix, quasi-polynomial, integer polyhedron, set, simplex, and generating-function tests. It standardizes exact representation comparisons and volume-overapproximation assertions.

## Risks
The representation comparison helpers are not semantic equality checks; they assume a specific ordering and canonical representation. Passing matrices by value can copy test data, which is acceptable for small fixtures but not ideal for large stress tests. Treating `nullopt` as infinity must stay aligned with volume API conventions.

## Test/Build Signals
Successful compilation of all including tests is the primary signal. Runtime signals come from downstream tests that use these helpers, especially matrix comparisons, quasi-polynomial representation checks, and `computeVolume` assertions.
