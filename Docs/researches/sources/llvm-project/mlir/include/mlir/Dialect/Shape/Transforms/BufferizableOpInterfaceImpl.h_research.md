# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shape/Transforms/BufferizableOpInterfaceImpl.h

## Purpose
Declares registration for external BufferizableOpInterface models for Shape dialect operations.

## Important APIs/data structures
- `shape::registerBufferizableOpInterfaceExternalModels(DialectRegistry &registry)` attaches Shape bufferization models to a dialect registry.

## Control flow
Bufferization setup code calls the registration function on a `DialectRegistry`; later dialect loading makes the external models available to one-shot or dialect conversion bufferization.

## Dependencies
Only forward-declares `DialectRegistry`, keeping this public header lightweight.

## Integration points
Used by bufferization pipelines that need Shape dialect ops to participate without baking bufferization implementations into core op definitions.

## Risks
If pipelines forget to register these external models, bufferization may fail or treat Shape ops conservatively. Header/API signature must match implementation.

## Test/build signals
Bufferization tests involving Shape ops should pass only when this registration is wired. Build checks implementation/header signature consistency.
