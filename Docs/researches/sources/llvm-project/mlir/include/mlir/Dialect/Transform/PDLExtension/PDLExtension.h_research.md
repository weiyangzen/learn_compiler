# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/PDLExtension/PDLExtension.h

## Purpose
Declares the public registry hook for the PDL extension of the Transform dialect.

## Important APIs/data structures
Exposes `mlir::transform::registerPDLExtension(DialectRegistry &dialectRegistry)`.

## Control flow
No implementation is present. Clients call the hook during dialect registry setup so PDL extension ops become available.

## Dependencies
Only forward declares `DialectRegistry`, minimizing compile-time coupling.

## Integration points
Used by tools and passes that interpret Transform IR containing `transform.pdl_match` or `transform.with_pdl_patterns`.

## Risks
Failure to register the extension prevents parsing or interpreting PDL transform scripts.

## Test/build signals
Compilation verifies the declaration. Integration tests should register the extension and parse/apply PDL-pattern transforms.
