# Research: sources/llvm-project/mlir/lib/CAPI/IR/AffineExpr.cpp

## Purpose
This file exposes MLIR affine expression construction, printing, simplification, classification, composition, shifting, and binary operand access through the C API.

## Important APIs/data structures
Important functions include `mlirAffineExprGetContext`, `mlirAffineExprEqual`, `mlirAffineExprPrint`, `mlirAffineExprDump`, `mlirAffineExprIsSymbolicOrConstant`, `mlirAffineExprIsPureAffine`, `mlirAffineExprIsMultipleOf`, `mlirAffineExprIsFunctionOfDim`, `mlirAffineExprCompose`, `mlirAffineExprShiftDims`, `mlirAffineExprShiftSymbols`, `mlirSimplifyAffineExpr`, `mlirAffineExprIsADim`, `mlirAffineDimExprGet`, `mlirAffineDimExprGetPosition`, `mlirAffineExprIsASymbol`, `mlirAffineSymbolExprGet`, `mlirAffineSymbolExprGetPosition`, `mlirAffineExprIsAConstant`, `mlirAffineConstantExprGet`, `mlirAffineExprIsAAdd`, `mlirAffineAddExprGet`, `mlirAffineExprIsAMul`, `mlirAffineMulExprGet`, `mlirAffineExprIsAMod`, `mlirAffineModExprGet`, `mlirAffineExprIsAFloorDiv`, `mlirAffineFloorDivExprGet`, `mlirAffineExprIsACeilDiv`, `mlirAffineCeilDivExprGet`, `mlirAffineExprIsABinary`, `mlirAffineBinaryOpExprGetLHS`, `mlirAffineBinaryOpExprGetRHS`. The wrappers cover `AffineExpr`, `AffineDimExpr`, `AffineSymbolExpr`, `AffineConstantExpr`, `AffineBinaryOpExpr`, `AffineExprKind`, `MlirAffineExpr`, `MlirAffineMap`, and callback-backed printing through `CallbackOstream`.

## Control Flow
Each C function unwraps `MlirAffineExpr`/`MlirContext`/`MlirAffineMap`, invokes the matching C++ query or factory, and wraps the result. Binary constructors use `getAffineBinaryOpExpr` with the requested `AffineExprKind`. Kind predicates either use `isa` or compare `getKind`; binary accessors cast to `AffineBinaryOpExpr` before returning LHS/RHS.

## Dependencies
Depends on public C headers for affine expressions/maps/IR, CAPI affine wrap helpers, CAPI utilities, and `mlir/IR/AffineExpr.h`.

## Integration Points
These wrappers are part of the core C API IR layer and are used by bindings that need to build affine maps, indexing maps, memref layouts, or dialect attributes containing affine expressions.

## Risks
Risks are unchecked casts for binary/dim/symbol/constant accessors, invalid positions or shifts supplied from C, and callback printing lifetime issues. Simplification and composition require callers to supply consistent dimension/symbol counts.

## Test/build signals
Build should compile the CAPI IR library. Tests should construct every expression kind, print/dump/equality-check them, compose with maps, simplify expressions, shift dims/symbols, and verify binary operand extraction.

