# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/DropUnitDims.cpp

## Purpose

`DropUnitDims.cpp` implements patterns and a pass for removing unit-extent dimensions that encode broadcasting or degenerate contraction dimensions. It rewrites Linalg generics, tensor pads, slice operations, and selected named contraction ops into rank-reduced forms, then adds canonicalization patterns to clean up reshapes, slices, fills, and empty tensors.

The file supports two rank-reduction strategies through `ControlDropUnitDims`: reassociative reshapes and rank-reducing extract/insert slices.

## Important APIs/data structures

- `MoveInitOperandsToInput` moves read init operands of all-parallel generics into inputs and replaces their outputs with fresh `tensor.empty` destinations.
- `replaceUnitDimIndexOps()` rewrites `linalg.index` ops for dropped dimensions to constant zero and renumbers remaining index ops.
- `ControlDropUnitDims::collapseValue()` and `expandValue()` collapse operands and expand results using either shape ops or rank-reducing slice ops.
- `UnitExtentReplacementInfo` records the replacement indexing map, reassociation indices, and target shape for one operand.
- `dropUnitExtentFromOperandMetadata()` computes per-operand metadata after dropping unit dimensions.
- `linalg::dropUnitDims()` is the core implementation for `IndexingMapOpInterface`, with a `GenericOp` overload that rebuilds the generic and clones its region.
- `DropUnitDims`, `DropPadUnitDims`, `RankReducedExtractSliceOp`, and `RankReducedInsertSliceOp` are the main unit-dim rewrite patterns.
- `LinalgFoldUnitExtentDimsPass` runs fold patterns with a walk driver, then cleanup/canonicalization greedily.
- `RankReduceContractionOps`, `RankReduceToUnBatched`, and `RankReduceMatmul` convert named contraction ops to lower-rank named ops.

## Control Flow

For `linalg.generic`, `dropUnitDims` first requires `DestinationStyleOpInterface` and valid indexing maps. It concatenates and inverts maps to find iteration dimensions whose trip count is one, filtered by `options.controlFn`. It creates a mapping from old loop dimensions to new loop dimensions, replacing dropped dimensions with affine constant zero.

For each operand, `dropUnitExtentFromOperandMetadata` removes unit dimensions from indexing-map results and target shapes, while recording reassociation groups. If no maps change or the new maps are not invertible, the rewrite fails. Collapsed operands are created with the configured strategy, the replacement op is built, `linalg.index` uses are fixed inside the new region, and changed tensor results are expanded back to original destination shape.

`DropPadUnitDims` applies similar rank reduction to `tensor.pad`, but only for source unit dimensions with zero low/high padding and constant padding values. It collapses the source, creates a lower-rank pad, then expands the result back.

Rank-reduced slice patterns convert extract/insert slice operations with unit dimensions to lower-rank slices plus reshape where needed. The pass runs these only for reassociative reshape mode.

Named contraction patterns collapse one unit batch or matrix dimension at a time and replace ops such as batch matmul with matmul, matmul with matvec/vecmat, and matvec/vecmat with dot. Results are expanded back when the original operation returned tensors.

## Dependencies

- Linalg pass declarations, IR, transform declarations, and utilities.
- Tensor ops and transforms: `EmptyOp`, `ExtractSliceOp`, `InsertSliceOp`, `ParallelInsertSliceOp`, `CollapseShapeOp`, `ExpandShapeOp`, `PadOp`, and empty folding patterns.
- MemRef transforms for resolving shaped type dims and rank-reducing subviews.
- Affine maps/expressions and arith constants.
- Greedy and walk pattern rewrite drivers.
- Reshape utility functions such as `getReassociationMapForFoldingUnitDims`.
- Contraction dimension inference from Linalg utilities.

## Integration Points

- `populateFoldUnitExtentDimsPatterns()` registers generic and pad unit-dim folding.
- `populateFoldUnitExtentDimsCanonicalizationPatterns()` registers cleanup patterns, rank-reduced slice rewrites, shape-op canonicalization, fill/empty folding, and memref dim-resolution patterns.
- `populateMoveInitOperandsToInputPattern()` exposes the init-to-input fix-up separately.
- `populateContractionOpRankReducingPatterns()` registers named contraction rank-reduction patterns.
- `LinalgFoldUnitExtentDimsPass` ties the fold and cleanup phases into the generated `linalg-fold-unit-extent-dims` pass infrastructure.

## Risks

- Unit-dim detection depends on invertible concatenated indexing maps and static operand shapes. Non-invertible maps or dynamic sizes block the rewrite.
- Encoded tensors and non-identity-layout memrefs are rejected by collapse/expand helpers to avoid changing layout semantics.
- `DropPadUnitDims` only handles constant padding values and zero padding on dimensions being removed.
- The two rank-reduction strategies produce different IR shapes; downstream canonicalization coverage must be maintained for both.
- Moving init operands to inputs changes operand ordering and region block arguments, so the cloning/mapping logic must stay aligned with GenericOp conventions.
- Named contraction rank reduction rejects user-defined maps and only reduces one dimension per rewrite; recursive greedy application is expected.

## Test/build signals

- Build signal is inclusion in `MLIRLinalgTransforms` and generated pass availability from `MLIRLinalgPassIncGen`.
- Positive tests should cover generic broadcast unit-dim folding, `linalg.index` rewriting, pad unit-dim folding, rank-reduced extract/insert slices, and both rank-reduction strategies.
- Pass tests should exercise `useRankReducingSlices` to select extract/insert-slice mode.
- Named contraction tests should cover batch matmul/matvec/vecmat unbatching, matmul to matvec/vecmat, and matvec/vecmat to dot.
- Negative tests should cover encoded tensors, non-identity memrefs, non-constant pad values, nonzero padding on removed dims, non-invertible maps, user-defined contraction maps, and dynamic dimensions that cannot be proven unit.
