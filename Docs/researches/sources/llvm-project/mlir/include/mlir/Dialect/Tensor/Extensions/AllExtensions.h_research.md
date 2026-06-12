# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/Extensions/AllExtensions.h

## Purpose
This header declares a single convenience registration entry point for all Tensor dialect extensions.

## Important APIs and Data Structures
The public API is `tensor::registerAllExtensions(DialectRegistry &registry)`. `DialectRegistry` is forward-declared to keep the header lightweight.

## Control Flow
Tools or clients call `registerAllExtensions` on a dialect registry when they want every Tensor dialect extension registered at once. The comments recommend registering specific extensions instead for most production use cases.

## Dependencies
The header only depends on the `mlir` and `mlir::tensor` namespaces plus a forward declaration of `DialectRegistry`. Actual extension dependencies live in the implementation.

## Integration Points
This file is useful for tools, tests, or broad integration binaries that want complete Tensor dialect extension coverage without naming each extension. It likely composes registration functions such as sharding interface external models.

## Risks
Registering all extensions can pull in more dependencies or behavior than a targeted user needs. Because it is intentionally broad, changes to the set of extensions can affect tools that use this entry point.

## Test and Build Signals
Build signals include successful compilation and linking of the Tensor extensions library. Tests should verify that calling this function registers all expected Tensor extension interfaces and ops in a fresh `DialectRegistry`.
