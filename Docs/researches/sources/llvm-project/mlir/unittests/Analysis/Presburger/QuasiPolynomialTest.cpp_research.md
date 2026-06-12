# Research: sources/llvm-project/mlir/unittests/Analysis/Presburger/QuasiPolynomialTest.cpp

## Purpose
This file tests Presburger `QuasiPolynomial` arithmetic and simplification. It verifies construction from coefficient and affine-factor representations, addition, subtraction, multiplication, scalar behavior, and simplification of like terms.

## Important APIs/Data Structures
The tests use `QuasiPolynomial`, `Fraction`, `SmallVector`, and comparison helper `EXPECT_EQ_REPR_QUASIPOLYNOMIAL` from `Utils.h`. A quasi-polynomial is represented by coefficients and a nested affine-factor structure over a fixed number of inputs.

## Control Flow
The arithmetic test constructs several quasi-polynomials and applies arithmetic operators, then compares the raw representation of the result with expected coefficient/factor lists. The simplification test creates expressions with duplicate or canceling terms, calls simplification through the API under test, and checks the compacted representation.

## Dependencies
The file depends on `mlir/Analysis/Presburger/QuasiPolynomial.h`, `Fraction.h`, local `Utils.h`, gtest, and gmock. It relies on exact rational arithmetic, not floating-point comparison.

## Integration Points
Quasi-polynomials are used by Presburger counting and generating-function workflows. These tests connect arithmetic normalization with representation-level equality helpers shared across Presburger tests.

## Risks
The equality helper explicitly compares representation rather than mathematical equivalence, so it is sensitive to canonicalization changes. Conversely, mathematically equal but differently ordered terms can fail if the canonical form changes intentionally.

## Test/Build Signals
Passing `QuasiPolynomialTest.arithmetic` and `QuasiPolynomialTest.simplify` confirms exact quasi-polynomial operations and representation simplification behave as expected.
