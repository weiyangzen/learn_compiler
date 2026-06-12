# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/IR/LinalgDialect.cpp

## Purpose

`LinalgDialect.cpp` implements Linalg dialect initialization, dialect-level interfaces, named structured-op region-builder registration, promised interface declarations, and dialect attribute verification.

## Important APIs/data structures

- `LinalgInlinerInterface` allows inlining into Linalg regions and allows Linalg operations to inline without special restrictions.
- `LinalgDialect::kMemoizedIndexingMapsAttrName` names the only dialect attribute accepted by the verifier.
- `has_region_builder` and `detect_has_region_builder` detect generated named ops that provide a `regionBuilder` method.
- `addNamedOpBuilderImpl()` and `addNamedOpBuilders()` populate `namedStructuredOpRegionBuilders`.
- `LinalgDialect::initialize()` registers generated attributes, generic/named/relayout operations, region builders, inliner interface, and promised interfaces.
- `verifyOperationAttribute()` rejects unsupported Linalg dialect attributes.

## Control Flow

Initialization first registers generated Linalg attributes and operation groups from TableGen includes. It then builds the mapping from operation name to region-builder function for named structured ops that expose `regionBuilder`. The dialect installs the inliner interface and declares promised implementations for sharding, subset, value-bounds, partial-reduction, tiling, and bufferization interfaces across specific operations and generated op lists.

Attribute verification allows only the memoized indexing maps attribute and emits an error for any other attribute in the Linalg dialect namespace.

## Dependencies

The file depends on generated Linalg op, structured-op, relayout-op, enum, attribute, and dialect includes. It also depends on affine, bufferization, math, memref, tensor, sharding, subset, value-bounds, inlining, and LLVM type-switch support.

## Integration Points

This is the central registration point for the Linalg dialect. Region-builder lookup supports named structured operation construction. Promised interfaces are fulfilled by other Linalg implementation files and transform libraries, allowing clients to query tiling, bufferization, sharding, subset, value-bounds, and partial-reduction behavior without loading every implementation eagerly.

## Risks

Promised interfaces must be implemented by linked code before clients query them; otherwise interface use can fail at runtime. The region-builder SFINAE map depends on generated op classes exposing the expected static method. Attribute verification is intentionally strict, so new Linalg dialect attributes must be added here or they will be rejected.

## Test/build signals

Build signals include successful inclusion of generated Linalg `.inc` files and linkage with promised-interface providers. Test signals include dialect loading, named-op region construction, rejection of unsupported dialect attributes, acceptance of memoized indexing maps, and successful interface queries for Linalg ops that promise tiling, bufferization, sharding, subset, and value-bounds behavior.
