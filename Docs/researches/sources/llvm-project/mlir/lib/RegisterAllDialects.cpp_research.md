# Research: sources/llvm-project/mlir/lib/RegisterAllDialects.cpp

## Purpose
Registers the full set of upstream MLIR dialects and many external interface models into a `DialectRegistry` or `MLIRContext`.

## Important APIs/data structures
Defines `mlir::registerAllDialects(DialectRegistry &)` and `mlir::registerAllDialects(MLIRContext &)`. Uses `registry.insert<...>()` for dialect classes and many `register...ExternalModels` calls for interfaces and target models.

## Control Flow
The registry overload inserts dialects, then registers external models for bufferization, value bounds, inlining, runtime verification, tiling, target interfaces, and related extension points. The context overload builds a registry and appends it to the context.

## Dependencies
Depends on headers for all included dialects, interfaces, and target registration hooks.

## Integration Points
Used by broad tools such as `mlir-opt` configurations that want all core dialects available without hand-registering each one.

## Risks
This file has a very large dependency surface and can increase build/link size. New dialects or external models must be kept in sync manually.

## Test/build signals
Build success validates symbol availability. Tool smoke tests that parse or transform dialects through `registerAllDialects` validate runtime coverage.
