# Research: sources/llvm-project/mlir/include/mlir/Dialect/Utils/ReshapeOpsUtils.h

## Purpose
`ReshapeOpsUtils.h` centralizes utility functions, verifiers, and canonicalization patterns for reshape-like operations such as tensor/memref expand and collapse shape. It provides common reassociation handling and slice/reshape simplification logic so dialects can implement reshape behavior consistently.

## Important APIs/Data Structures
The file defines `ReassociationIndices`, `ReassociationIndicesRef`, and `ReassociationExprs`, plus `getReassociationAttrName`. Core helpers include `composeReassociationIndices`, `convertReassociationIndicesToExprs`, `getSymbolLessAffineMaps`, `getReassociationIndicesAttribute`, `convertReassociationMapsToIndices`, `getReassociationIndicesForReshape`, `getReassociationIndicesForCollapse`, and `isReassociationValid`.

Template utilities include `foldReshapeOp`, `verifyReshapeLikeTypes`, `ComposeReassociativeReshapeOps`, `ComposeCollapseOfExpandOp`, and `ComposeExpandOfCollapseOp`. Slice-related APIs include `reshapeLikeShapesAreCompatible`, `getSlicedDimensions`, `getLinearizedDimensions`, `SliceFromCollapseHelper`, `CollapseShapeRankReducingSliceSimplificationInfo`, and `getSimplifyCollapseShapeWithRankReducingSliceInfo`. Packing support is represented by `PackingMetadata` and packing-position helpers declared later in the file.

## Control Flow
Verification first checks rank relationships, reassociation count, map dimensionality, contiguity, then delegates to shape-compatibility checks. Folding handles identity reshapes, constant dense elements, inverse reshape chains, and safe producer-consumer collapses/expansions. Composition patterns inspect defining reshape operations, reject non-identity memref layouts, compose or rediscover reassociation groups, then replace the current op with a simpler reshape or cast.

`SliceFromCollapseHelper` is initialized with reassociation indices, collapse input/output shapes, and slice ranges. Its methods map tiled linearized dimensions back to source `extract_slice` ranges and destination `insert_slice` ranges.

## Dependencies
The header includes arith operations, static-value utilities, op implementation support, and pattern rewriting support. It depends on shaped types, affine maps/expressions, `DenseElementsAttr`, `PatternRewriter`, `OpRewritePattern`, `Range`, and `OpFoldResult`.

## Integration Points
Tensor and memref reshape ops use these routines for parsing-compatible reassociation attributes, type verification, folding, and canonicalization. Slice simplification utilities integrate with tensor `extract_slice`/`insert_slice` rewrites and reshape tiling. The pattern templates are designed to be instantiated by concrete dialect ops and their cast/dim/tensor operation types.

## Risks
Dynamic dimensions are handled conservatively; folds are only valid when dynamic ambiguity is bounded, such as fewer than two dynamic dimensions in relevant slices. Non-identity memref layouts block several patterns to avoid changing layout semantics. Incorrect reassociation composition can change element order, so contiguity and shape compatibility checks are critical.

## Test/Build Signals
The header is covered indirectly by reshape verifier and canonicalization tests in tensor/memref dialect test suites. Compile-time signals come from dialect libraries instantiating the template patterns. Runtime/build failures would likely appear as invalid op verification, failed pattern compilation, or changed canonicalized MLIR output.
