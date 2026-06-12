# Research: sources/llvm-project/mlir/include/mlir/Dialect/CommonFolders.h

## Purpose
Provides template helpers for common MLIR constant-folding behavior shared by dialect operations.

## Important APIs/Data Structures
The central APIs are `constFoldBinaryOpConditional`, `constFoldBinaryOp`, and unary folding counterparts. Templates parameterize scalar attribute element types, result element types, optional UB `PoisonAttr` propagation, and calculation callbacks returning either values or `std::optional` values.

## Control Flow
The helpers first propagate poison when enabled, reject missing or mismatched typed attributes, fold scalar typed attributes directly, fold splat element attributes without expansion, and otherwise iterate dense element attributes element-by-element to build a result attribute.

## Dependencies
Includes MLIR attribute/type headers, builtin attribute interfaces, shaped type support, LLVM ArrayRef/STL helpers, and an optional forward declaration of `ub::PoisonAttr`.

## Integration Points
Included by dialect op implementations that want uniform folding of scalar and shaped constants without duplicating splat/dense handling.

## Risks
Template defaults can accidentally require the UB dialect unless callers opt out with `void` poison semantics. Type equality checks, shaped result casts, and callback optionality must align with op verifier rules.

## Test/Build Signals
Build signals are template instantiation in dialect implementations. Test signals are constant-folding lit tests for scalar, splat, dense, mismatched-type, failure-returning, and poison-propagating cases.
