# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/TransposeConv2D.cpp

## Purpose

`TransposeConv2D.cpp` implements a targeted Linalg rewrite that converts NHWC/FHWC 2D convolution operations into equivalent NHWC/HWCF convolution operations by inserting a filter transpose. It supports both the regular and quantized named convolution variants.

## Important APIs/data structures

- `transposeConv2DHelper<FHWCConvOp, HWCFConvOp>` is the shared implementation for the conversion.
- `ConvConverter<FHWCConvOp, HWCFConvOp>` wraps the helper as an `OpRewritePattern`.
- Public helpers `transposeConv2D(RewriterBase &, Conv2DNhwcFhwcOp)` and `transposeConv2D(RewriterBase &, Conv2DNhwcFhwcQOp)` expose the transformation as functional APIs.
- `populateTransposeConv2DPatterns` adds patterns for `Conv2DNhwcFhwcOp` to `Conv2DNhwcHwcfOp` and `Conv2DNhwcFhwcQOp` to `Conv2DNhwcHwcfQOp`.
- The fixed filter permutation is `{1, 2, 3, 0}`, moving filter layout from FHWC to HWCF.

## Control Flow

The helper computes the transposed filter shape by applying the fixed permutation to the original filter tensor or memref shape. It then allocates an output container for the transpose: `tensor.empty` for tensor semantics or `memref.alloc` for memref semantics. A `linalg.transpose` reads the original filter and writes the transposed filter. For tensors, the transpose result becomes the new filter operand; for memrefs, the allocated destination is used after the transpose side effect.

The helper copies the original input list, replaces the second input with the transposed filter, preserves the original outputs, strides, dilations, and optional result type, creates the HWCF convolution op, and replaces the original FHWC convolution. The pattern wrapper simply invokes this helper and reports failure if it fails.

## Dependencies

The file depends on Linalg named convolution and transpose ops, tensor empty allocation, memref allocation, builtin shaped types, pattern rewriting, and dialect conversion support. It assumes the convolution operands follow the named-op convention where operand 0 is the input image and operand 1 is the filter.

## Integration Points

The public `transposeConv2D` functions can be called directly by transform code. `populateTransposeConv2DPatterns` integrates the rewrite into pattern-driven pass pipelines. The rewrite produces standard `linalg.transpose` plus HWCF convolution ops, making it a staging transform for later canonicalization, bufferization, fusion, or target-specific lowering.

## Risks

The implementation assumes a statically known rank-4 filter layout and a fixed FHWC-to-HWCF permutation. It derives the transpose element type from the image input rather than directly from the filter, which is valid only when the filter and input element types match as expected by these conv ops. The memref path allocates a new buffer and relies on later cleanup/lowering to manage allocation lifetime. The rewrite preserves strides and dilations but does not perform additional semantic checks beyond the source op type.

## Test/build signals

Build signals include successful compilation against the Linalg named convolution op classes. Test signals include pattern tests showing regular and quantized `conv_2d_nhwc_fhwc` converted to `conv_2d_nhwc_hwcf`, correct insertion of `linalg.transpose` with permutation `[1, 2, 3, 0]`, preservation of strides, dilations, outputs, and result types, and coverage for both tensor-result and memref/DPS-only forms.
