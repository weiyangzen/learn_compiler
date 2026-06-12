# Research: sources/llvm-project/mlir/lib/Interfaces/Utils/InferIntRangeCommon.cpp

## Purpose
This file implements reusable integer range transfer functions for operations shared by the `arith` and `index` dialects. It covers arithmetic, division, remainder, min/max, bitwise ops, shifts, comparisons, shaped dimension queries, and affine expression inference.

## Important APIs/data structures
Important APIs include `inferIndexOp`, `extRange`, `extUIRange`, `extSIRange`, `truncRange`, `inferAdd`, `inferSub`, `inferMul`, `inferDivU`, `inferCeilDivU`, `inferDivS`, `inferCeilDivS`, `inferFloorDivS`, `inferRemS`, `inferRemU`, `inferMaxS`, `inferMaxU`, `inferMinS`, `inferMinU`, `inferAnd`, `inferOr`, `inferXor`, `inferShl`, `inferShrS`, `inferShrU`, `evaluatePred`, `inferShapedDimOpInterface`, and `inferAffineExpr`.

## Control Flow
Generic helpers compute conservative min/max bounds through APInt arithmetic callbacks and widen to maximal ranges on overflow. Index handling compares 32-bit and 64-bit interpretations and unions when truncation disagrees. Arithmetic functions combine signed and unsigned facts, often by intersection. Division and remainder functions handle zero-divisor uncertainty conservatively. Bitwise functions widen varying bits. Affine inference recursively evaluates expression nodes and clamps positive divisors for affine div/mod semantics.

## Dependencies
It depends on `InferIntRangeCommon.h`, affine expressions, `InferIntRangeInterface`, `ShapedOpInterfaces`, LLVM APInt/STL utilities, and debug logging.

## Integration Points
Dialect range inference implementations call these helpers to avoid duplicating transfer functions. `inferShapedDimOpInterface` connects shaped dimension operations to integer range analysis.

## Risks
Range inference must stay sound around overflow, signed/unsigned reinterpretation, division by zero, INT_MIN corner cases, and truncation rollover. Several paths deliberately return maximal ranges when precise reasoning is unsafe.

## Test/build signals
Signals include integer range analysis tests for arithmetic overflow flags, division/remainder edge cases, index-width behavior, affine expression inference, shaped dim bounds, and build of `MLIRInferIntRangeCommon`.
