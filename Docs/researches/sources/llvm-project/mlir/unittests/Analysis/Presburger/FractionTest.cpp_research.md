# Research: sources/llvm-project/mlir/unittests/Analysis/Presburger/FractionTest.cpp

## Purpose
`FractionTest.cpp` validates basic exact-rational arithmetic and comparison behavior for the Presburger `Fraction` type.

## Important APIs/Data Structures
The tests use `Fraction`, `DynamicAPInt`, free functions `floor` and `ceil`, arithmetic operators, compound assignment operators, relational operators, and equality normalization.

## Control Flow
The file contains five tests. They check integer extraction for denominator one, floor/ceil around a non-integer rational, reduction of positive and negative fractions, arithmetic and compound assignment on two rationals, and relational/equality behavior for equivalent values.

## Dependencies
It includes `mlir/Analysis/Presburger/Fraction.h`, local `Utils.h`, GoogleMock, and GoogleTest.

## Integration Points
It is compiled into `MLIRPresburgerTests`. Fraction arithmetic is foundational for Barvinok, generating functions, quasi-polynomials, and matrix routines in the Presburger library.

## Risks
Coverage is intentionally small and does not test zero denominators, overflow behavior, very large APInts, or mixed-sign edge cases beyond one negative reduction.

## Test/Build Signals
Passing tests confirm normalization, exact arithmetic, integer extraction, floor/ceil, and comparison behavior for common fraction cases.
