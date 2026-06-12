# Research: sources/llvm-project/mlir/include/mlir-c/AffineExpr.h

## Purpose
This header exposes MLIR affine expressions through the C API.

## Important APIs/Data Structures
It defines opaque `MlirAffineExpr` and declares context, equality, null-check, print/dump, symbolic/pure-affine predicates, divisor/multiple/function-of-dim analysis, composition, dimension/symbol shifting, simplification, and constructors/accessors for dim, symbol, constant, add, mul, mod, floor-div, ceil-div, and generic binary expressions.

## Control Flow
There is no runtime control flow in the header beyond inline null checking. C clients construct or receive opaque expressions, classify them with predicate functions, inspect subtype-specific fields, and combine or transform expressions through exported functions implemented elsewhere.

## Dependencies
Dependencies are `mlir-c/IR.h`, a forward declaration of `MlirAffineMap`, and C linkage/export macros.

## Integration Points
It integrates with affine maps through `mlirAffineExprCompose` and with printing through `MlirStringCallback`. It is also consumed by Python interop and by affine-map/attribute APIs that wrap affine expressions.

## Risks
Risks include assertions or undefined expectations if subtype accessors are called on the wrong expression kind, confusion between null expression and constant zero, and caller responsibility for correct dimension/symbol counts during simplification and shifting.

## Test/Build Signals
Build signals are the header guard, `extern "C"` compatibility, and use of `MLIR_CAPI_EXPORTED` declarations. API tests would exercise construction, equality, printing, kind predicates, and simplification results.
