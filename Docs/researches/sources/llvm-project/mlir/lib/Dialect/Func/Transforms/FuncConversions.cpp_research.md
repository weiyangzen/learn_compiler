# Research: sources/llvm-project/mlir/lib/Dialect/Func/Transforms/FuncConversions.cpp

## Purpose
This file provides reusable conversion patterns and legality helpers for Func dialect operations and branch/return operations during type conversion.

## Important APIs/data structures
Public APIs include `populateCallOpTypeConversionPattern`, `populateBranchOpInterfaceTypeConversionPattern`, `isLegalForBranchOpInterfaceTypeConversionPattern`, `populateReturnOpTypeConversionPattern`, `isLegalForReturnOpTypeConversionPattern`, and `isNotBranchOpInterfaceOrReturnLikeOp`. Local patterns include `CallOpSignatureConversion`, `BranchOpInterfaceTypeConversion`, and `ReturnOpTypeConversion`.

## Control flow
`CallOpSignatureConversion` converts each original call result type through a `TypeConverter`, tracks how many converted values replace each old result, creates a new `func.call` with flattened converted operands and converted result types, then replaces the old op with multiple value ranges. `BranchOpInterfaceTypeConversion` rewrites only forwarded successor operands in branch-like terminators, optionally filtering by a callback. `ReturnOpTypeConversion` replaces `func.return` with flattened converted operands. Legality helpers check whether branch successor operands or return ops are legal under the converter and classify terminators outside direct `func.func` bodies as not requiring these patterns.

## Dependencies
The file depends on Func conversion declarations, Func ops, dialect conversion infrastructure, `BranchOpInterface`, `TypeConverter`, and rewrite patterns.

## Integration points
Function signature conversion and partial conversion passes call these population and legality helpers to keep calls, branch terminators, and returns consistent with converted function/block signatures.

## Risks
One-to-N result conversion requires exact replacement slicing; errors can mis-map old call results. Branch conversion modifies only successor forwarded operands, so callback filtering must align with block argument conversion. `isNotBranchOpInterfaceOrReturnLikeOp` intentionally ignores terminators in nested regions, which is appropriate for function-boundary conversion but can hide nested illegal terminators from a pass that expected global conversion.

## Test/build signals
The file builds into `MLIRFuncTransforms`. Tests should cover call result expansion/collapse, branch forwarded operand conversion, callback-filtered branch conversion, return operand conversion, and dynamic legality classification for function-body versus nested terminators.
