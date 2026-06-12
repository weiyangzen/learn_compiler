# Research: sources/llvm-project/mlir/include/mlir/Analysis/Presburger/Fraction.h

## Purpose
`Fraction.h` defines a lightweight rational-number type for Presburger analysis. It supports arithmetic, comparison, normalization, floor/ceil, rounding, and printing over `llvm::DynamicAPInt` numerators and denominators.

## Important APIs/Data Structures
`Fraction` stores `num` and `den`, with the invariant that the denominator is positive and the sign is carried by the numerator. Constructors accept `DynamicAPInt` and `int64_t` combinations. `getAsInteger` asserts exact integrality before returning `num / den`.

Free functions and operators include `compare`, `floor`, `ceil`, unary minus, relational operators, `abs`, `reduce`, arithmetic operators, compound assignment operators, `round`, and stream insertion.

## Control Flow
Construction normalizes denominator sign. Arithmetic combines numerators and denominators in the usual rational form and calls `reduce` to divide by the GCD. Comparisons cross-multiply rather than reduce first. `floor` and `ceil` delegate to integer division helpers for signed `DynamicAPInt` values.

## Dependencies
The header depends on `llvm::DynamicAPInt` and `llvm::raw_ostream`. It also relies on arithmetic helpers such as `gcd`, `floorDiv`, and `ceilDiv` available with the included LLVM integer support.

## Integration Points
`Fraction` is the rational scalar type for `FracMatrix`, Barvinok generating functions, quasipolynomials, rational lexicographic minima, Gram-Schmidt, LLL, and determinant/inversion routines in the Presburger subsystem.

## Risks
The header warns that overflow may occur if numerator or denominator values are not representable by 64-bit integers in some operations. Division by a zero fraction is not guarded in the operator itself beyond downstream integer behavior. `round` uses a simple positive-remainder comparison and deserves care for negative fractions. `getAsInteger` and denominator-positive invariants are assertion-reliant.

## Test/Build Signals
Tests should cover sign normalization, reduction, arithmetic, comparison across unreduced fractions, floor/ceil for negative and positive values, integer extraction assertions, printing, and compound assignment. Build signals include changes in `DynamicAPInt` arithmetic APIs or integer division helper names.
