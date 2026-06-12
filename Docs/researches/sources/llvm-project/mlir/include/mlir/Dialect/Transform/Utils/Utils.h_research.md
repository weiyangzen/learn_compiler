# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/Utils/Utils.h

## Purpose
Declares custom assembly parser/printer hooks for mixed static/dynamic index lists in Transform dialect ops.

## Important APIs/data structures
`printPackedOrDynamicIndexList` prints either a packed transform handle or a list containing SSA operands and integer attributes. `parsePackedOrDynamicIndexList` parses the corresponding custom directive into optional packed operand, packed type, unresolved operands, optional operand types, and `DenseI64ArrayAttr`.

## Control flow
Printer flow chooses between packed-handle form and explicit mixed list form. Parser flow accepts the same grammar, resolving either a single packed handle or a sequence of integer literals and SSA values.

## Dependencies
Depends on MLIR `OpImplementation`, `Value`, `ValueRange`, `TypeRange`, `OperandRange`, and support aliases.

## Integration points
Used by Transform dialect ops whose assembly needs compact representation of indices that may be static integers, dynamic params, or packed handles.

## Risks
Parser and printer must stay inverse to avoid unstable round trips. Optional type parsing must match op assembly formats that either carry or omit explicit dynamic operand types.

## Test/build signals
Parser/printer round-trip tests for packed-only, mixed static/dynamic, typed, and untyped directive forms validate these hooks.
