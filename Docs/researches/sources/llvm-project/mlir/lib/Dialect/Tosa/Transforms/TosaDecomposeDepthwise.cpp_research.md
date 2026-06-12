# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/TosaDecomposeDepthwise.cpp

## Purpose

This file provides rewrite patterns for decomposing selected `tosa.depthwise_conv2d` operations into simpler TOSA operations. The implemented decomposition recognizes 1x1 depthwise convolutions with unit stride and rewrites them into reshape, optional cast/zero-point adjustment/pad, elementwise multiply, reshape, and bias add.

## Important APIs/data structures

- `DepthwiseConv2DIsMul` is an `OpRewritePattern<tosa::DepthwiseConv2DOp>`.
- `populateTosaDecomposeDepthwise(MLIRContext *, RewritePatternSet &)` registers the pattern.
- The rewrite uses `tosa::ReshapeOp`, `tosa::CastOp`, `tosa::ConstOp`, `tosa::SubOp`, `tosa::PadOp`, `tosa::MulOp`, and `tosa::AddOp`.
- Utility calls include `getTosaConstShape` for shape constants and `EqualizeRanks` for broadcast-compatible operands.
- Zero-point access and validation use `getInputZeroPoint`, `getWeightZeroPoint`, `verifyInputZeroPoint`, and `verifyWeightZeroPoint` on the op.

## Control Flow

The pattern first rejects unsupported cases: dynamic non-batch input/output dimensions, non-static weights, non-unit strides, non-1x1 kernels, unsupported non-int/non-float element types, unknown zero points, or invalid nonzero zero points. It reshapes the input from `[N,H,W,C]` to `[N,H,W,C,1]`, casts input and weight to the result element type when necessary, subtracts scalar zero-point tensors when zero points are nonzero, and pads the reshaped input when the original convolution has padding. It then equalizes ranks, creates a shift-0 tensor for `tosa.mul`, multiplies the reshaped input by the weights to produce `[N,H,W,C,M]`, reshapes back to the original output shape `[N,H,W,C*M]`, equalizes ranks with the bias, and replaces the original depthwise op with `tosa.add`.

## Dependencies

The implementation depends on TOSA IR operation definitions, generated pass declarations, conversion utilities, builtin shaped types, and MLIR pattern rewriting. It relies on TOSA verification helpers for zero-point rules and on shape utility functions to materialize TOSA shape constants.

## Integration Points

`populateTosaDecomposeDepthwise` is called by higher-level TOSA decomposition passes or pipelines that assemble rewrite sets. The replacement remains entirely in the TOSA dialect, so it integrates with later TOSA-to-linalg, TOSA canonicalization, and validation passes without introducing non-TOSA compute operations.

## Risks

- The rewrite only applies to 1x1 kernels with stride 1 and static non-batch dimensions; broader depthwise cases remain unchanged.
- Padding is applied after adding a singleton channel multiplier dimension, and the code expands the original 4-value pad into a 10-value rank-5 padding vector. Shape mistakes here would affect spatial alignment.
- The pad constant uses `inputETy` even after possible input cast to result element type, so type interactions around cast-plus-padding need test coverage.
- Zero-point subtraction introduces extra constants and `tosa.sub` operations; quantized edge cases depend on correct zero-point verification.

## Test/build signals

Build validation comes through `MLIRTosaTransforms`. Behavioral tests should check successful 1x1 decomposition for integer and float inputs, bias broadcasting, zero-point subtraction, padded and unpadded cases, cast insertion when input/weight/result element types differ, and negative cases for dynamic shapes, non-unit stride, and non-1x1 kernels.
