# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/Transforms/AllInterfaces.h

## Purpose
This header declares a single entry point for registering all external interface implementations associated with the Linalg dialect.

## Important APIs/Data Structures
The public API is `mlir::linalg::registerAllDialectInterfaceImplementations(DialectRegistry &registry)`. `DialectRegistry` is forward-declared to keep the header lightweight.

## Control Flow
There is no local implementation. Compiler setup code calls this function during dialect registry configuration, and the implementation delegates to individual interface model registration hooks.

## Dependencies
The header depends on MLIR's `DialectRegistry` concept and the corresponding implementation file. It conceptually aggregates registrations from headers such as bufferizable, tiling, sharding, runtime-verifiable, subset insertion, and value-bounds interface implementations.

## Integration Points
This is the convenience hook for tools and pipelines that want all Linalg external models available without calling each registration function manually. It integrates Linalg with bufferization, tiling, sharding, subset insertion, runtime verification, and value-bound analyses.

## Risks
If a new external model is added but not included in the aggregate implementation, clients using only this hook will silently miss behavior. Conversely, registering all interfaces may pull in more dialect dependencies than a minimal tool expects.

## Test/Build Signals
Compilation verifies signature consistency. Integration tests should use only this aggregate registration and then exercise each expected external interface on representative Linalg ops.
