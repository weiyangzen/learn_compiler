# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/BubbleUpExtractSlice.cpp

## Purpose

This file implements a rewrite pattern that moves `tensor.extract_slice` above a producing Linalg operation. The goal is to compute only the requested slice by slicing operands first and cloning a smaller Linalg operation.

## Important APIs/data structures

- `BubbleUpExtractSliceOpPattern` rewrites `tensor::ExtractSliceOp`.
- `LinalgOp` provides DPS operand access, indexing maps, loop shape maps, and cloning support.
- `makeTiledShapes` computes sliced/tiled operands for the Linalg operation.
- `populateBubbleUpExtractSliceOpPatterns` installs the pattern in a `RewritePatternSet`.

## Control Flow

The pattern matches an extract slice whose source is a Linalg op. It requires the Linalg op to have one use, exactly one DPS init, pure tensor semantics, a unit-stride slice, no rank reduction, and a projected-permutation output indexing map.

It computes loop bounds from operand dimensions through `getShapesToLoopsMap`. It initializes tile offsets to zero and tile sizes to loop bounds, then overwrites the loop dimensions that feed the output according to the slice offsets and sizes. It creates tiled operands with `makeTiledShapes`, computes result tensor types from tiled init operands, clones the Linalg op with those operands and result types, and replaces the original extract slice with the cloned op results.

## Dependencies

The file depends on Affine operations for composed affine applications, Linalg IR, Linalg transform utilities, and Linalg utility functions.

## Integration Points

The population function is used by transform/pattern pipelines that want to reduce computation before or after tiling. `LinalgTransformOps.cpp` references extract-slice bubbling patterns as part of cleanup or sinking/canonicalization workflows.

## Risks

The pattern is conservative: multiple uses, multiple outputs, rank-reducing slices, non-unit strides, buffer semantics, and non-projected-permutation output maps are rejected. The transformation assumes omitted partial-tile checks are acceptable for the computed tiled shapes. Incorrect loop-bound or indexing-map assumptions could change semantics by slicing the wrong operand dimensions.

## Test/build signals

Tests should verify the positive rewrite for a single-output tensor Linalg op followed by a full-rank unit-stride extract slice, and negative tests for multiple users, multiple outputs, non-unit stride, rank reduction, and non-projected output maps. Build coverage comes from compiling the pattern population function and any pipelines that include it.
