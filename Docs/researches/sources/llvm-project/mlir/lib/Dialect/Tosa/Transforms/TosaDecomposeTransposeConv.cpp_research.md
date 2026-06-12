# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/TosaDecomposeTransposeConv.cpp

## Purpose

This file decomposes `tosa.transpose_conv2d` into regular TOSA operations. It has one rewrite for non-strided transpose convolution, which maps directly to reversed-kernel `tosa.conv2d`, and one rewrite for strided transpose convolution, which reshapes/transposes weights and convolution results to emulate stride behavior with standard TOSA ops.

## Important APIs/data structures

- `TransposeConvNonStridedConverter` rewrites stride-1 transpose convolution.
- `TransposeConvStridedConverter` rewrites transpose convolution with at least one non-one stride.
- `populateTosaDecomposeTransposeConv(MLIRContext *, RewritePatternSet &)` registers both patterns.
- The rewrite uses `tosa::ReverseOp`, `tosa::Conv2DOp`, `tosa::PadOp`, `tosa::ReshapeOp`, `tosa::TransposeOp`, `tosa::SliceOp`, `tosa::ConstOp`, and `tosa::AddOp`.
- Utility dependencies include `getTosaConstShape`, `createPadConstTensor`, `createZeroPointTensor`, `CreateOpAndInferShape`, and `EqualizeRanks`.

## Control Flow

The non-strided pattern requires all strides to be 1, static non-batch input/output dimensions, static weights, and static bias. It converts transpose-convolution output padding into regular convolution padding by adding `kernel - 1`, reverses weights along height and width, creates a `tosa.conv2d` with stride and dilation set to one, and replaces the original op.

The strided pattern rejects stride-1 cases and requires static non-batch input/output dimensions plus static weights and bias. It pads weights to multiples of the stride, validates input/weight zero points, creates pad constants from zero points, factors weight height/width into stride components, transposes stride factors into the output-channel dimension, collapses them, and reverses spatial dimensions. It pads the input, creates a widened zero bias, runs a regular convolution with unit stride, reshapes/transposes/reshapes the convolution result to reintroduce striding spatially, slices and pads to match the requested output shape and out-pad semantics, equalizes rank with the original bias, and replaces the transpose convolution with a final `tosa.add`.

## Dependencies

The source depends on TOSA IR, generated transform pass declarations, and TOSA conversion utilities. It relies heavily on inferred shapes from `CreateOpAndInferShape`, and on operation-level zero-point helpers from the TOSA IR implementation.

## Integration Points

`populateTosaDecomposeTransposeConv` contributes patterns to TOSA decomposition pipelines. The decomposition stays in the TOSA dialect, enabling later passes that know how to lower standard convolution, pad, reshape, transpose, reverse, slice, and add but not transpose convolution. It also interacts with TOSA verifier logic for `TransposeConv2DOp`, `Conv2DOp`, zero points, and bias broadcasting.

## Risks

- The strided rewrite is shape-sensitive and assumes static non-batch spatial sizes; dynamic spatial cases are intentionally not rewritten.
- The code constructs `weightPadConst` with `input` as the source value while using `weightZpVal`; if input and weight element types differ in supported cases, this deserves scrutiny.
- Slice and result padding calculations mix negative and positive out-pad semantics; off-by-one errors would produce valid-looking but numerically shifted outputs.
- The rewritten path expands one operation into many, so later canonicalization and shape inference quality strongly affect readability and downstream lowering.

## Test/build signals

Build validation is through `MLIRTosaTransforms`. Behavioral tests should cover stride-1 decomposition, strided decomposition for asymmetric output padding, nonzero zero points, weight padding when kernel dimensions are not multiples of stride, bias broadcasting, and negative cases for dynamic spatial shapes or missing static zero-point constants.
