# Research: sources/llvm-project/mlir/include/mlir/Interfaces/CastInterfaces.h

## Purpose
Declares handwritten support hooks for MLIR cast operation interfaces and includes generated interface declarations.

## Important APIs and Data Structures
`impl::foldCastInterfaceOp` folds no-op casts. `impl::verifyCastInterfaceOp` verifies cast compatibility. `builtin::registerCastOpInterfaceExternalModels` registers external models for builtin dialect operations.

## Control Flow
The generated trait code calls the declared fold and verify helpers. External model registration is invoked through a `DialectRegistry`.

## Dependencies
Includes `mlir/IR/OpDefinition.h` and generated `mlir/Interfaces/CastInterfaces.h.inc`; forward declares `DialectRegistry`.

## Integration Points
Used by operations implementing `CastOpInterface`, canonicalization/folding infrastructure, verifier paths, and builtin external model registration.

## Risks
No-op fold behavior depends on result/input arity and types matching interface expectations. Missing external model registration prevents builtin casts from participating through the interface.

## Test and Build Signals
Cast folding tests, verifier tests for incompatible casts, and external model registration tests validate this header's declared hooks.
