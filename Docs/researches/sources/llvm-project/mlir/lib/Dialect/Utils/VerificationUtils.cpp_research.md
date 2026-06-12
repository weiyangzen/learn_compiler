# Research: sources/llvm-project/mlir/lib/Dialect/Utils/VerificationUtils.cpp

## Purpose
Implements small shared verifier helpers for shaped types and dynamic dimension operands.

## Important APIs/data structures
`verifyDynamicDimensionCount` checks that a shaped type's dynamic dimension count matches a `ValueRange` of dynamic sizes. `verifyRanksMatch` compares ranks of two shaped types, treating unranked types as compatible. `verifyElementTypesMatch` compares element types and emits named diagnostics.

## Control Flow
Each helper performs one validation and returns `success()` or emits an op error. Rank verification exits early when either side is unranked. Dynamic dimension verification compares `getNumDynamicDims()` with the number of supplied dynamic sizes.

## Dependencies
Depends on the verification utility header and MLIR shaped type/operation diagnostic APIs.

## Integration Points
Used by dialect operation verifiers that need consistent diagnostics for dynamic sizes, rank matching, or element-type matching.

## Risks
These helpers are intentionally narrow. They do not validate full shape compatibility, static dimension equality, layouts, or encoding attributes.

## Test/build signals
Tests should cover diagnostic text for mismatched dynamic size counts, rank mismatches, element-type mismatches, and success with unranked types. Build signal is `MLIRDialectUtils`.
