# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/Vector.h

## Purpose
This header declares C API registration for the Vector dialect and includes generated C declarations for Vector transform passes.

## Important APIs/Data Structures
- `MLIR_DECLARE_CAPI_DIALECT_REGISTRATION(Vector, vector)` declares the Vector dialect handle getter.
- `mlir/Dialect/Vector/Transforms/Passes.capi.h.inc` provides generated Vector pass C APIs.
- The header documents the register/load distinction for contexts.

## Control Flow
Clients register the dialect handle with a context or registry and then load the dialect before using its operations, attributes, or types. Pass manager and parser flows may load registered dialects automatically.

## Dependencies
It depends on `mlir-c/IR.h` and the generated Vector pass CAPI include.

## Integration Points
The header is used by C clients that parse/build Vector IR or configure Vector transformation pipelines.

## Risks
The generated include must exist in the build tree. A registered-but-unloaded dialect may still be unavailable for direct construction until explicitly loaded or auto-loaded by parser/pass manager behavior.

## Test/Build Signals
Look for CAPI tests that load Vector, run generated Vector pass constructors, and parse Vector operations after dialect registration.
