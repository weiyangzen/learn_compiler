# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/Transforms/BufferizableOpInterfaceImpl.h

## Purpose
This header declares registration for Linalg external models of `BufferizableOpInterface`.

## Important APIs/Data Structures
The key API is `mlir::linalg::registerBufferizableOpInterfaceExternalModels(DialectRegistry &registry)`. It uses a forward-declared `DialectRegistry`.

## Control Flow
Clients call the registration function before running bufferization or bufferization-aware transforms. The implementation attaches external bufferization behavior to Linalg operations.

## Dependencies
The header is intentionally minimal and depends on implementation code for actual model definitions. It is tied to MLIR's bufferization framework and external model registration mechanism.

## Integration Points
This registration is required for one-shot bufferization and transform ops that bufferize or reason about Linalg operations, such as allocation materialization and destination-passing rewrites. It may be included by the aggregate `AllInterfaces.h` implementation.

## Risks
Missing registration can cause bufferization to reject Linalg ops or use overly generic behavior. Changes to Linalg op operands/results must stay synchronized with bufferization model semantics to avoid aliasing, allocation, or copy bugs.

## Test/Build Signals
Compilation verifies the declaration. Functional tests should run bufferization with this registration over tensor-based Linalg ops, destination operands, pack/unpack-style relayouts, and cases requiring aliasing decisions.
