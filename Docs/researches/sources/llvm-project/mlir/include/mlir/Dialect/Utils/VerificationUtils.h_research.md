# Research: sources/llvm-project/mlir/include/mlir/Dialect/Utils/VerificationUtils.h

## Purpose
`VerificationUtils.h` declares reusable verification helpers for common shaped-type checks across MLIR dialects. It reduces duplicate verifier code for dynamic dimension counts, rank compatibility, and element-type compatibility.

## Important APIs/Data Structures
The declared functions are `verifyDynamicDimensionCount`, `verifyRanksMatch`, and `verifyElementTypesMatch`. They operate on `Operation *`, `ShapedType`, `ValueRange`, and diagnostic labels supplied as `StringRef`.

## Control Flow
Each helper returns `LogicalResult`. On success the caller can continue verification; on failure the helper emits an operation error explaining the mismatch. `verifyRanksMatch` treats unranked shaped types as compatible, allowing callers to accept partially known shape information.

## Dependencies
The header includes builtin types, operation definitions, and MLIR support utilities. It intentionally exposes only declarations, leaving diagnostic formatting and exact comparison logic in the corresponding implementation file.

## Integration Points
Dialect operation verifiers can call these helpers from generated or handwritten `verify` methods. They are especially relevant for operations with dynamic size operands or paired shaped operands/results that should agree in rank or element type.

## Risks
These helpers encode common rather than dialect-specific invariants. Callers must still verify layout, memory space, affine maps, shape equality, dynamic/static dimension semantics, and other operation-specific constraints.

## Test/Build Signals
Build coverage comes from dialect libraries linking the implementation. Verifier tests should exercise both accepted and rejected IR for mismatched dynamic counts, ranks, and element types.
