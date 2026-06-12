# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/IR/Linalg.h

## Purpose
Provides the public C++ include for the Linalg dialect, including utility declarations, generated dialect/enums/attributes/interfaces/ops, and convenience specializations for transposed matmul forms.

## Important APIs/data structures
- Utility declarations include `generateLibraryCallName`, `makeAffineDimExprs`, `extractOrIdentityMap`, `concat`, `createOrFoldDimOp`, and `createFoldedDimOp`.
- Includes generated dialect declarations, enum declarations, attribute classes, interfaces, and op classes.
- Winograd helpers map between `(m, r)` parameters and `WinogradConv2DFmr`.
- `getPackedOuterShapeWithoutTransposition` supports `linalg::PackOp` and `linalg::UnPackOp`.
- `MatmulTransposeAOp`, `MatmulTransposeBOp`, `BatchMatmulTransposeAOp`, and `BatchMatmulTransposeBOp` are C++ wrapper specializations over generated matmul/batch_matmul ops with custom default indexing maps, builders, creators, `isDefaultIndexingMaps`, and `classof`.

## Control flow
The header combines hand-written declarations with generated includes. Utility functions are implemented elsewhere. The transposed matmul wrapper classes construct specific affine indexing maps in their builders and use `classof`/`isDefaultIndexingMaps` to recognize generated ops with those maps.

## Dependencies
Includes tensor, dialect-utils, affine, builtin, diagnostics, dialect, type utility, control-flow, destination-style, infer-type, side-effect, tiling, and view-like interfaces. Generated content depends on the Linalg IR CMake/TableGen rules.

## Integration points
This is the main include used by Linalg clients. It bridges hand-written utilities, generated ODS classes, structured op interfaces, and specialized C++ conveniences over named structured ops.

## Risks
Generated include order is important because wrapper classes derive from generated op classes. The specialized transpose wrappers intentionally resolve to the base op `TypeID`, so users must understand they are views over specific indexing-map forms rather than separate operation names.

## Test/build signals
Successful compilation validates all generated includes and wrapper inheritance. Tests should cover library call name mangling, dim-op creation for tensor/memref values, Winograd enum conversion, pack/unpack outer shape helpers, and recognition/building of transposed matmul variants.
