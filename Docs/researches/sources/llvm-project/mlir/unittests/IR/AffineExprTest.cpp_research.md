# Research: sources/llvm-project/mlir/unittests/IR/AffineExprTest.cpp

## Purpose
This file tests affine expression construction, folding, simplification, commutativity, and regression cases around division/modulo behavior.

## Important APIs/Data Structures
The key APIs are `AffineExpr`, `AffineExprKind`, `OpBuilder` affine expression factories, `getAffineBinaryOpExpr`, `floorDiv`, `ceilDiv`, `simplifyAffineExpr`, and `getLargestKnownDivisor`.

## Control Flow
Tests construct dimension, symbol, and constant expressions, apply overloaded arithmetic operators or explicit binary builders, and assert expression kinds, equality, or printed form. Regression tests ensure unsupported negative-mod rewrites and flattener edge cases do not reappear.

## Dependencies
Dependencies include affine expression IR, builders, LLVM raw string streams, and gtest.

## Integration Points
The file validates foundational affine expression APIs used by affine maps, analyses, canonicalization, and lowering passes.

## Risks
Some assertions depend on exact simplification choices and string printing. Legitimate canonicalization changes may require updating expected forms.

## Test/Build Signals
Passing tests signal stable affine operator construction, safe constant folding around divide-by-zero and overflow, commutative simplification, division simplification, and specific modulo/floordiv regressions.
