# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/WinogradConv2D.cpp

## Purpose

This file implements Winograd Conv2D transformation support for MLIR Linalg. It rewrites `linalg.conv_2d_nhwc_fhwc` into Winograd filter, input, batched-matmul, and output transform operations, and it also decomposes the Winograd transform ops into lower-level tensor, SCF, Linalg matmul, fill, generic, affine, and arith operations.

The implementation is based on the Winograd formula for minimal filtering. It includes constant transform matrices for `F(2x2, 3x3)`, `F(4x4, 3x3)`, and `F(2x2, 5x5)`, with partial-transform support for `(r x 1)` and `(1 x r)` filters.

## Important APIs/data structures

`TransformMatrix` stores a constant matrix table plus row count, column count, and an optional scalar factor used by output transforms. `create2DTransformMatrix` converts these arrays into `DenseFPElementsAttr`-backed `arith.constant` tensors.

The top-level public APIs are `winogradConv2D`, `decomposeWinogradFilterTransformOp`, `decomposeWinogradInputTransformOp`, `decomposeWinogradOutputTransformOp`, `populateWinogradConv2DPatterns`, and `populateDecomposeWinogradOpsPatterns`.

Core transform helpers are `filterTransform`, `inputTransform`, `matrixMultiply`, and `outputTransform`. They create the staged Winograd computation: transform filter, transform tiled input, multiply transformed data, and transform the result back to output layout.

Tensor slice helpers are `extract2DDataFrom4D`, `extract2DDataFrom6D`, `insert2DDataTo4D`, and `insert2DDataTo6D`. They isolate or update two-dimensional tiles embedded inside 4D or 6D tensors.

Alignment helpers `padToAlignedTensor` and `extractFromAlignedTensor` pad input/output tensors to full Winograd tile coverage and trim the padded output back to the original shape.

Pattern classes `WinogradConv2DNhwcFhwc`, `DecomposeWinogradFilterTransform`, `DecomposeWinogradInputTransform`, and `DecomposeWinogradOutputTransform` expose the helpers through MLIR rewrite patterns.

## Control Flow

`winogradConv2DHelper` is the main rewrite path for `linalg::Conv2DNhwcFhwcOp`. It first verifies pure tensor semantics, static input and filter shapes, unit dilations, unit strides, and filter shapes matching `(r x r)`, `(r x 1)`, or `(1 x r)` for the selected `WinogradConv2DFmr`.

After validation, it computes whether left and right transforms are needed, derives `m`, `r`, alpha dimensions, tile counts, and aligned input/output dimensions. It creates a `WinogradFilterTransformOp`, pads input if needed, creates a `WinogradInputTransformOp`, calls `matrixMultiply` to emit a collapsed `linalg.batch_matmul` over transformed tensors, optionally pads output, creates a `WinogradOutputTransformOp`, trims unaligned output, and replaces the original convolution.

`filterTransform` loops over filter `F` and `C`, extracts each `H x W` filter tile, optionally applies `G x g` and then `(G x g) x G^T` through `linalg.matmul`, and inserts transformed tiles into an `(alphaH, alphaW, C, F)` tensor.

`inputTransform` loops over tile height, tile width, `N`, and `C`. It computes input offsets as tile index times `m` for active dimensions, extracts each `alphaH x alphaW` input patch, optionally applies `B^T x d` and then `(B^T x d) x B`, and inserts into `(alphaH, alphaW, tileH, tileW, N, C)`.

`matrixMultiply` collapses the transformed filter from 4D to 3D and the transformed input from 6D to 3D, performs `linalg.batch_matmul` over the alpha dimension and channel reduction, then expands the result back to `(alphaH, alphaW, tileH, tileW, N, F)`.

`outputTransform` loops over tiles, `N`, and `F`, extracts transformed result tiles, optionally applies `A^T` on the left and `A` on the right, handles scalar factors for some matrix tables by a small `linalg.generic`, adds into the output tile, and inserts into the NHWF output tensor at tile-scaled offsets.

The decomposition helpers call the corresponding transform function, infer one-sided transform cases from tensor shapes, replace the transform op with the decomposed result, and return the defining operation.

## Dependencies

The file depends on MLIR Affine, Arith, Linalg, Tensor, static value utilities, and LLVM math helpers. It uses `scf::buildLoopNest` without directly including SCF headers in this file, relying on included Linalg/utility headers for the available declarations.

It depends on Linalg IR definitions for `Conv2DNhwcFhwcOp`, `WinogradFilterTransformOp`, `WinogradInputTransformOp`, `WinogradOutputTransformOp`, `MatmulOp`, `BatchMatmulOp`, `FillOp`, and `GenericOp`. It also depends on the `WinogradConv2DFmr` enum and `getFmrFromWinogradConv2DFmr` helper from the Linalg dialect APIs.

Tensor dependencies include `tensor.empty`, `tensor.extract_slice`, `tensor.insert_slice`, `tensor.collapse_shape`, and `tensor.expand_shape`. Affine dependencies compute tile offsets with `affine.apply`.

## Integration Points

`populateWinogradConv2DPatterns` inserts the Conv2D rewrite pattern for a selected `WinogradConv2DFmr`. This is the pass-level hook that turns eligible NHWC/FHWC convolutions into Winograd transform operations and matmul.

`populateDecomposeWinogradOpsPatterns` inserts decomposition patterns for all three Winograd transform ops. This separates the high-level algorithm rewrite from lowering of the transform ops into standard Linalg/Tensor/SCF constructs.

The generated `linalg.matmul`, `linalg.batch_matmul`, `linalg.fill`, and `linalg.generic` operations can feed existing Linalg tiling, fusion, vectorization, bufferization, and lowering pipelines. Padding and slice operations integrate with tensor canonicalization and later bufferization.

## Risks

Only pure tensor `linalg.conv_2d_nhwc_fhwc` is supported. Memref semantics and other Conv2D layouts are deliberately not handled.

The helper requires static input and filter shapes, unit stride, and unit dilation. Output shape is used as a shaped type and tile calculations assume known dimensions; dynamic output scenarios are not a focus here.

The implementation only supports transform matrices explicitly listed in the file. Adding new Winograd variants requires adding all matrix tables and registering them in each transform map.

All transform matrices are floating-point constants, and `create2DTransformMatrix` asserts that the element type is float. Integer convolution is not supported through this implementation.

Padding to aligned tiles changes intermediate tensor sizes. Correctness depends on high padding with zero values and on trimming the final output when dimensions are not tile-aligned.

The output transform applies scalar factors for selected variants through floating-point multiply/add in a `linalg.generic`. This is numerically sensitive and should be covered by tests for the variants with non-unit scalar factors.

## Test/build signals

Build signals include successful compilation against Linalg Winograd op definitions, Tensor slice/reshape APIs, SCF loop nest builders, and Affine apply builders.

Behavioral tests should cover successful rewrites for `F_2_3`, `F_4_3`, and `F_2_5`, including square, vertical-only, and horizontal-only filters. Tests should check generated transform ops from Conv2D and decomposed low-level IR from each transform op.

Negative tests should verify rejection of memref convolutions, non-static input/filter shapes, non-unit strides, non-unit dilations, unsupported filter sizes, unsupported layouts, and non-floating element types where transform matrix creation would be invalid.

Numerical or end-to-end tests should compare the transformed pipeline with direct convolution for aligned and unaligned output sizes, especially cases requiring input padding, output padding, output trimming, and scalar-factor output transforms.
