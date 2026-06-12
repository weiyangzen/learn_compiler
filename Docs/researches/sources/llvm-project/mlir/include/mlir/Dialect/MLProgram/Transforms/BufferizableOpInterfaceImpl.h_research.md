# Research: sources/llvm-project/mlir/include/mlir/Dialect/MLProgram/Transforms/BufferizableOpInterfaceImpl.h

## Purpose
This header declares registration of external BufferizableOpInterface models for MLProgram operations. It lets bufferization infrastructure learn MLProgram-specific behavior without placing those implementations in the core op declarations.

## Important APIs/data structures
The only public API is `mlir::ml_program::registerBufferizableOpInterfaceExternalModels(DialectRegistry &registry)`. It forward-declares `DialectRegistry`.

## Control flow
At runtime, clients call the registration function with a dialect registry before loading or transforming IR. The implementation is expected to attach external interface models to MLProgram ops in that registry.

## Dependencies
The header depends only on a forward declaration of `mlir::DialectRegistry`; concrete bufferization headers are intentionally avoided here to keep the public include light.

## Integration points
This function integrates MLProgram with one-shot or dialect-interface-driven bufferization pipelines. It is typically called by pass pipelines or dialect registration code that wants bufferizable behavior available for MLProgram ops.

## Risks
If registration is omitted, bufferization may treat MLProgram ops as unsupported or use less precise fallback behavior. Because models are external, declarations and implementation must remain synchronized with operation definitions.

## Test/build signals
Compile-time signal is successful inclusion by transform registration code. Runtime/pass tests should verify bufferization behavior with MLProgram ops after calling the registration function.
