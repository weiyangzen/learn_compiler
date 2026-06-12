# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shape/Transforms/Passes.h

## Purpose
Public header for Shape transform pass declarations, rewrite pattern population helpers, and generated pass registration.

## Important APIs/data structures
- Includes generated Shape pass declarations via `GEN_PASS_DECL`.
- `populateShapeRewritePatterns` collects Shape dialect rewrite patterns.
- `populateRemoveShapeConstraintsPatterns` replaces all shape constraints with passing witnesses, eliminating `cstr_` operations.
- Includes generated registration via `GEN_PASS_REGISTRATION`.

## Control flow
Clients include this header to register Shape passes or populate pattern sets. Constraint-removal pattern population is typically followed by canonicalization/dead-code elimination.

## Dependencies
Depends on MLIR pass infrastructure and generated `Passes.h.inc`; forward-declares conversion and func-related classes.

## Integration points
Used by shape lowering, canonicalization, outline-shape-computation, and pipelines that want to erase runtime shape assertions.

## Risks
Constraint removal intentionally weakens/removes assertion behavior by replacing constraints with true witnesses; it must only run in contexts where that is acceptable. Generated declarations must match `Passes.td`.

## Test/build signals
Shape pass registration tests, pattern rewrite tests, and constraint-removal tests should validate the declared APIs.
