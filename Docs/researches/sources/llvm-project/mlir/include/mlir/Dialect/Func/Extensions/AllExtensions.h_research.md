# Research: sources/llvm-project/mlir/include/mlir/Dialect/Func/Extensions/AllExtensions.h

## Purpose
Declares a convenience registration entry point for all Func dialect extensions.

## Important APIs/Data Structures
The public API is `func::registerAllExtensions(DialectRegistry &registry)`.

## Control Flow
Tools call this helper to register every available Func extension into a dialect registry instead of selecting individual extension registrations.

## Dependencies
Depends only on a forward declaration of `DialectRegistry`.

## Integration Points
Integrated by tools or test drivers that intentionally want all Func extensions enabled.

## Risks
Using the aggregate helper can pull in more extension behavior than a library expects. For production pipelines, specific extension registration may be preferable.

## Test/Build Signals
Build signals are compilation of extension registration implementations. Tests should ensure all individual Func extensions become available after calling this helper.
