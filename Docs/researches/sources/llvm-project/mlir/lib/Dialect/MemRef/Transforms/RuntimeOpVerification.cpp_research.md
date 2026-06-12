# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/RuntimeOpVerification.cpp

## Purpose
This file registers external `RuntimeVerifiableOpInterface` models for MemRef operations. The models emit runtime `cf.assert` checks for alignment, casts, copies, dim indices, memory accesses, subviews, and expand-shape constraints.

## Important APIs/data structures
Interface models are defined for `AssumeAlignmentOp`, `CastOp`, `CopyOp`, `DimOp`, load/store-like ops, `SubViewOp`, and `ExpandShapeOp`. The helper `generateInBoundsCheck` emits lower/upper-bound predicates. `registerRuntimeVerifiableOpInterfaceExternalModels` attaches the models to the MemRef dialect.

## Control Flow
Each model implements `generateRuntimeVerification`. Alignment checks extract the aligned pointer as an index and test modulus. Cast checks verify rank, static dimensions, offset, and static strides using `memref.extract_strided_metadata`. Copy checks compare dynamic dimensions between source and target. Dim and load/store checks assert indices are in bounds. Subview checks validate offsets and final accessed positions, with special treatment for empty slices. Expand-shape checks ensure static result dimensions in a reassociation group divide the source dimension evenly.

## Dependencies
The file depends on MemRef runtime verification declarations, Affine, Arith, ControlFlow, MemRef IR, MemRefUtils, SCF, and `RuntimeVerifiableOpInterface`. Generated checks can create Affine, Arith, CF, and SCF operations.

## Integration Points
The registration function adds a MemRef dialect extension to a `DialectRegistry` and loads required dialects into the context when attached. Runtime verification infrastructure can then ask MemRef operations to materialize checks before execution or lowering.

## Risks
Unranked copy verification is not implemented. Cast verification creates a helper cast to a fully dynamic strided type because unranked memrefs lack direct offset/stride extraction. Subview verification sets insertion points per dimension, so ordering must be preserved carefully. Reinterpret casts intentionally have no runtime verification model here.

## Test/build signals
Tests should check emitted `cf.assert` operations for each modeled op, including dynamic/static cast cases, empty and non-empty subviews, copy dimension mismatches, and expand-shape divisibility. Build signals include interface registration and dependencies on CF and SCF dialects.
