# Research: sources/llvm-project/mlir/include/mlir/InitAllExtensions.h

## Purpose
Declares a helper for registering all MLIR dialect extensions with a dialect registry.

## Important APIs and Data Structures
The public API is `registerAllExtensions(DialectRegistry &registry)`.

## Control Flow
The header declares the aggregate registration entry point. The implementation is expected to append extension registration callbacks to the provided registry.

## Dependencies
Only forward declares `DialectRegistry`.

## Integration Points
Useful in general-purpose tools that want all available dialect extension hooks. The header comments caution compiler builders to register only extensions required by their pipelines.

## Risks
All-extension registration can pull in unnecessary dependencies or behavior and may make tool behavior less explicit. Targeted pipelines should avoid this broad helper when reproducibility matters.

## Test and Build Signals
Tests should verify that extension-provided interfaces or conversions become available after calling the helper. Build signal is successful linkage with the extension registration implementation.
