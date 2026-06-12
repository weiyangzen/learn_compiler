# Research: sources/llvm-project/mlir/include/mlir/Dialect/Arith/Transforms/BufferizableOpInterfaceImpl.h

## Purpose
This header declares registration for Arith external models of bufferization interfaces. It lets one-shot or dialect bufferization reason about Arith operations without baking bufferization behavior into the core Arith op definitions.

## Important APIs/Data Structures
The exposed function is `mlir::arith::registerBufferizableOpInterfaceExternalModels(DialectRegistry &registry)`. The only data structure referenced is `DialectRegistry`.

## Control Flow
The registration function is invoked during setup. Once registered, bufferization can dispatch through external interface models for Arith operations.

## Dependencies
The header uses forward declarations and has no direct include dependency on bufferization headers. Implementations supply the concrete model definitions.

## Integration Points
This registration point connects Arith to bufferization pipelines, especially for tensor or scalar operations that need to be classified as bufferizable, read-only, or otherwise safe in bufferization analysis.

## Risks
If the external models are not registered, bufferization may reject or conservatively handle Arith operations. Since the file is declaration-only, semantic drift must be caught by implementation and pipeline tests.

## Test/Build Signals
Build tests should ensure the symbol is linked. Bufferization tests with Arith operations are the meaningful behavioral signal.
