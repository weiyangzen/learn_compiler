# Research: sources/llvm-project/mlir/include/mlir/Dialect/PDL/IR/PDLTypes.h

## Purpose
Public C++ header for PDL dialect types and type helpers.

## Important APIs/Data Structures
Declares `mlir::pdl::PDLType` as the base class for all PDL handle types, with `classof(Type)`. Declares `getRangeElementTypeOrSelf(Type)`. Expands generated type classes from `PDLOpsTypes.h.inc`.

## Control Flow
No control flow is implemented here beyond generated type declarations. Runtime behavior is provided by the generated and corresponding implementation files.

## Dependencies
Includes `mlir/IR/Types.h` and generated PDL type definitions.

## Integration Points
Used by PDL and PDLInterp operation headers. Operation constraints in TableGen map to these generated type classes, and lowering/interpreter code can use `PDLType` and the range helper to reason about single handles versus ranges.

## Risks
`PDLType` is a base wrapper over `Type`; consumers must still distinguish concrete generated subclasses. Range element handling is a common source of verifier and lowering mistakes when mixing `!pdl.value` with `!pdl.range<value>`.

## Test/Build Signals
Compilation verifies generated type availability. Type parser/printer tests and verifier tests for `!pdl.range<...>` are the relevant behavioral signals.
