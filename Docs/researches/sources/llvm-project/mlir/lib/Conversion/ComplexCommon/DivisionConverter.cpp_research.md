# Research: sources/llvm-project/mlir/lib/Conversion/ComplexCommon/DivisionConverter.cpp

## Purpose
Provides shared routines for lowering complex division into either LLVM dialect floating-point operations or standard Arith/Math operations.

## Important APIs/data structures
Exports four functions under `mlir::complex`: `convertDivToLLVMUsingAlgebraic`, `convertDivToStandardUsingAlgebraic`, `convertDivToLLVMUsingRangeReduction`, and `convertDivToStandardUsingRangeReduction`. Inputs are real/imaginary `Value`s for lhs and rhs, fast-math attributes, and output pointers for result real/imaginary values.

## Control Flow
The algebraic variants compute numerator and squared norm directly. The range-reduction variants implement Smith-style complex division: choose the stable ratio based on denominator component magnitudes, then patch NaN-heavy results for zero denominators, infinite numerators, and infinite denominators using comparisons, copies of signs, infinities, zeros, and selects.

## Dependencies
Uses LLVM dialect floating-point/arithmetic operations for LLVM lowering and Arith/Math dialect operations for standard lowering. It depends on `APFloat` semantics through MLIR attributes for infinity and constants.

## Integration Points
Called by `ComplexToLLVM.cpp` and `ComplexToStandard.cpp` from their `complex.div` patterns based on `complex::ComplexRangeFlags`.

## Risks
The improved algorithm is numerically subtle and mirrors special-case behavior across two dialect implementations. Any mismatch between LLVM and standard variants can create target-dependent results. Fast-math flags may legally remove NaN/Inf assumptions if used incorrectly.

## Test/build signals
Tests should cover ordinary division, denominator components with very different magnitudes, zero denominator, infinite numerator, infinite denominator, NaN propagation, and both `basic` and `improved` range modes for LLVM and standard conversions.
