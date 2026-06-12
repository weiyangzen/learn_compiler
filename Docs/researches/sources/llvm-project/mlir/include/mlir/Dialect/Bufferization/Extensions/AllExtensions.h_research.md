# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/Extensions/AllExtensions.h

## Purpose
Declares a convenience registration hook for all Bufferization dialect extensions.

## Important APIs/Data Structures
`bufferization::registerAllExtensions(DialectRegistry &registry)` is the exported API.

## Control Flow
A tool or pipeline calls this function on a dialect registry to install all available Bufferization external models/extensions at once.

## Dependencies
It depends only on `DialectRegistry` at the API boundary; implementation pulls in individual extension registrations.

## Integration Points
Useful for MLIR tools or downstream pipelines that need complete Bufferization behavior without manually naming every extension.

## Risks
Adding extensions changes the behavior of this aggregate registration, so downstream users may get new external models implicitly.

## Test/Build Signals
Compilation of the extension library and tests that register all extensions and bufferize dialect-specific ops validate it.
