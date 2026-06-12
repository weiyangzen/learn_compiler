# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/IRDLExtension/IRDLExtension.h

## Purpose
Declares the public registration hook for the IRDL extension of the Transform dialect.

## Important APIs/data structures
Exposes `mlir::transform::registerIRDLExtension(DialectRegistry &dialectRegistry)` and forward declares `DialectRegistry`.

## Control flow
No implementation is present. Callers pass a registry, and the implementation is expected to add extension ops and dependent dialect registrations.

## Dependencies
Only depends on the MLIR namespace and `DialectRegistry` forward declaration, keeping the header light.

## Integration points
Clients use this in tools or pipelines that want Transform dialect scripts to use `transform.irdl.*` operations.

## Risks
If the extension is not registered, parsing or interpreting IRDL transform ops will fail even though generated op headers exist.

## Test/build signals
Compilation verifies the declaration. Integration tests should register the extension and parse/apply IRDL matching transform scripts.
