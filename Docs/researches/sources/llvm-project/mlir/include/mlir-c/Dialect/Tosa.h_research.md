# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/Tosa.h

## Purpose
This header declares the C API registration hook for the TOSA dialect and includes generated C declarations for TOSA transformation passes.

## Important APIs/Data Structures
- `MLIR_DECLARE_CAPI_DIALECT_REGISTRATION(Tosa, tosa)` declares the TOSA dialect-handle getter.
- `mlir/Dialect/Tosa/Transforms/Passes.capi.h.inc` supplies generated pass registration and creation declarations.
- All handle mechanics are inherited from `mlir-c/IR.h`.

## Control Flow
The header contains no executable logic. Runtime use flows through the generic `MlirDialectHandle` functions: fetch the TOSA handle, insert or register it, then load the dialect into an `MlirContext`.

## Dependencies
It directly depends on `mlir-c/IR.h` and a generated TOSA passes CAPI include.

## Integration Points
It is the C-facing bridge for TOSA parser/build users and pass-pipeline users outside C++.

## Risks
The generated pass include is a build-time dependency. Header inclusion alone does not make TOSA operations available; the dialect must be registered or loaded in the target context.

## Test/Build Signals
Builds should prove the generated include exists and the exported TOSA dialect handle links. C API tests should load TOSA and instantiate or parse TOSA IR through an initialized context.
