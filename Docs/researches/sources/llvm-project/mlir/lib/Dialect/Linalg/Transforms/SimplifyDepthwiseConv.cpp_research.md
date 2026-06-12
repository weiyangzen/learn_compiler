# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/SimplifyDepthwiseConv.cpp

## Purpose

This file implements a canonicalizing pass and patterns that simplify depthwise convolution ops whose channel multiplier dimension is one. It rewrites `DepthwiseConv2DNhwcHwcmOp` and its quantized variant to the corresponding `Hwc` forms by collapsing and re-expanding tensor dimensions.

## Important APIs/data structures

- `populateSimplifyDepthwiseConvPatterns` registers the two rewrite patterns.
- `SimplifyDepthwiseConvPass` runs the patterns greedily.
- `matchAndReplaceDepthwiseConv` contains the shared rewrite for quantized and non-quantized ops.
- `SimplifyDepthwiseConvOp` targets `DepthwiseConv2DNhwcHwcmOp`.
- `SimplifyDepthwiseConvQOp` targets `DepthwiseConv2DNhwcHwcmQOp`.
- Helper `getIndicesVector` builds reassociation index ranges.

## Control Flow

The matcher first requires a Linalg op with pure tensor semantics and ranked tensor types for kernel, init, and result. It only rewrites when `kernel` dimension 3 is exactly `1`. It collapses the kernel from HWCM to HWC and collapses the init/result-like tensor by merging the final two dimensions. It then creates either `DepthwiseConv2DNhwcHwcOp` or `DepthwiseConv2DNhwcHwcQOp`, preserving pruned attributes along with strides and dilations. The new convolution result is expanded back to the original result type, replacing the original op.

## Dependencies

The file depends on Linalg passes, Linalg IR, transform declarations, tensor reshape ops, pattern rewriting, greedy rewrite driver, and LLVM `TypeSwitch`.

## Integration Points

The pattern hook can be used directly by transformation pipelines, while the pass wrapper exposes the simplification through the generated pass infrastructure. It integrates with named depthwise convolution ops and tensor reshape canonicalization.

## Risks

The rewrite is tensor-only and rejects memref forms. It assumes the multiplier dimension is statically known and equal to one. Shape reassociation must match the named op layout exactly, or the expanded result could differ from the original layout. Attribute preservation relies on `getPrunedAttributeList`.

## Test/build signals

Build signals include generated `SimplifyDepthwiseConvPass` definitions and named convolution op availability. Test signals should include non-quantized and quantized rewrites, multiplier-one acceptance, multiplier-not-one rejection, memref rejection, dynamic/ranked type constraints, stride/dilation preservation, and final `tensor.expand_shape` back to the original result type.
