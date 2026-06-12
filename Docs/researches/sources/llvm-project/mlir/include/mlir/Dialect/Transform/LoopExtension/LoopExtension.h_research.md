# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/LoopExtension/LoopExtension.h

## Purpose
Declares the registration entry point for the loop extension of the Transform dialect.

## Important APIs/data structures
Exposes `mlir::transform::registerLoopExtension(DialectRegistry &dialectRegistry)`.

## Control flow
No implementation is present. Runtime flow is external: clients call the function during dialect registry setup.

## Dependencies
Only forward declares `DialectRegistry`, keeping inclusion cost minimal.

## Integration points
Tools register this extension to make loop-specific transform ops available for parsing, verification, and interpretation.

## Risks
Scripts using loop extension ops fail to parse or apply if the registry hook is omitted.

## Test/build signals
Compilation of callers and integration tests that register the extension and parse `transform.loop.*` operations validate the header.
