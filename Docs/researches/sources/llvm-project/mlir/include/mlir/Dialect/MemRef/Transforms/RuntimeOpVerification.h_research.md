# Research: sources/llvm-project/mlir/include/mlir/Dialect/MemRef/Transforms/RuntimeOpVerification.h

## Purpose
Declares registration for MemRef external models that support runtime-verifiable operation interfaces.

## Important APIs/data structures
The public API is `mlir::memref::registerRuntimeVerifiableOpInterfaceExternalModels(DialectRegistry &registry)`.

## Control flow
No verification logic appears here. Callers register external models with a `DialectRegistry`; later runtime verification infrastructure can query MemRef operations through those interfaces.

## Dependencies
The only required type is `DialectRegistry`, forward-declared to keep the header small.

## Integration points
This hook integrates MemRef operations with generic runtime verification passes that may insert checks for memory access, shape, or operation preconditions.

## Risks
If registration is omitted, runtime verification may miss MemRef-specific checks. If the external models are too aggressive, they can insert invalid checks or report unsupported conditions for legal MemRef programs.

## Test/build signals
Build coverage comes from compiling and linking the registration symbol. Behavioral coverage should include runtime-verification tests over MemRef operations after external model registration.
