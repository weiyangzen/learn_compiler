# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/ConvertConv2DToImg2Col.cpp

## Purpose

`ConvertConv2DToImg2Col.cpp` rewrites selected 2D Linalg convolution named ops into img2col-style tensor reshapes plus generic matrix-like computations. The transforms expose convolution as column tensor construction followed by matmul, batch matvec, or explicit generic dot-product forms.

The supported ops are `Conv2DNhwcHwcfOp`, `DepthwiseConv2DNhwcHwcOp`, `Conv2DNchwFchwOp`, and `Conv2DNhwcFhwcOp`. All rewrites require pure tensor semantics, static input and filter shapes, and unit dilations.

## Important APIs/data structures

- `hasAllOneValues()` checks dilation attributes.
- `createAdd()` and `createMul()` build arithmetic for integer, floating-point, and complex element types. `createMul()` converts operands to the accumulator type with signed extension semantics.
- `getConvolvedExpr()` creates affine expressions of the form `outputIndex * stride + filterIndex`.
- `Im2ColToOperandsExprs` records filter/channel/output affine expressions recovered from the column-tensor iteration space.
- `Im2ColToInputDimsExprs` records affine expressions for mapping img2col indices back to input tensor indices.
- `getIm2ColInputExpressions()` composes delinearized output/filter expressions with stride formulas.
- Four overloads of `rewriteInIm2Col()` implement the concrete named-op rewrites.
- Four `OpRewritePattern` wrapper classes call the overloads and are registered by `populateConvertConv2DToImg2ColPatterns()`.

## Control Flow

Each rewrite begins by checking tensor semantics, static input/filter shape, and all-one dilations. It then derives convolution dimensions from the input, filter, and output tensor shapes.

For NHWC/HWCF and NHWC/FHWC variants, the transform collapses the filter and output tensors into matrix-like shapes, builds a column tensor with `tensor.empty`, fills it using a `linalg.generic` whose affine map indexes the original input as `stride * output + filter`, then emits a second `linalg.generic` with multiply-add body and a reduction dimension. The result is expanded back to the original output shape and replaces the convolution.

For NCHW/FCHW, the same idea is adapted to channel-first layout: the filter becomes `{oc, ic * fh * fw}`, the output becomes `{n, oc, oh * ow}`, and the generic computation indexes lhs/rhs/result with maps that model `M x K * (B x) K x N`.

For depthwise NHWC/HWC, the transform first builds transpose-like `linalg.generic` operations so channels are outermost. It constructs `{n, c, oh, ow, fh, fw}` img2col data, collapses it and the filter/output into batch matvec-compatible shapes, emits `linalg::BatchMatvecOp`, expands the result, and transposes it back to NHWC.

## Dependencies

- Linalg named ops, `linalg::GenericOp`, `BatchMatvecOp`, `YieldOp`, and tensor destination-style semantics.
- Tensor reshape and allocation ops: `tensor::EmptyOp`, `CollapseShapeOp`, `ExpandShapeOp`.
- Affine utilities: `delinearize`, `AffineMap`, `AffineExpr`, `bindDims`, and expression composition.
- Arithmetic and complex dialect ops for generated multiply/add bodies.
- Structured op utilities for iterator types and scalar dtype conversion.
- Reshape utility types such as `ReassociationIndices`.

## Integration Points

- `populateConvertConv2DToImg2ColPatterns` inserts all four conversion patterns into a rewrite set used by Linalg transform pipelines.
- The rewrites replace high-level convolution named ops with combinations of Linalg generic/named ops and tensor shape ops, enabling later canonicalization, tiling, vectorization, bufferization, or library lowering.
- The generated img2col `linalg.generic` operations use affine maps that preserve stride behavior while dropping direct convolution semantics.
- Depthwise conversion integrates with `BatchMatvecOp`, allowing downstream passes that recognize matvec-style contractions to optimize it further.

## Risks

- Dynamic input or filter shapes are rejected. Output shape values are also assumed usable for static arithmetic in several shape products.
- Dilation is unsupported except all-one values.
- The rewrites can expand memory use by materializing img2col tensors, which is profitable only when downstream optimization or target lowering benefits from the matrix form.
- Several computations multiply static dimensions such as `fh * fw * ic`; overflow or invalid static shape assumptions would be serious for very large shapes.
- Layout-specific code paths are easy to mix up. Each variant has different collapse reassociations and affine indexing maps.
- Depthwise conversion creates multiple transpose generics, which can introduce extra work if not folded or optimized later.

## Test/build signals

- Build signal is successful compilation in `MLIRLinalgTransforms` with Affine, Arith, Complex, Tensor, and Linalg dependencies.
- Positive tests should check each supported convolution op with static shapes, strides, and unit dilation, verifying the expected img2col tensor shape and final `tensor.expand_shape`/transpose restoration.
- Negative tests should cover non-tensor semantics, dynamic input/filter shapes, and non-unit dilations.
- Numeric tests should include integer, float, and complex element types to exercise `createMul`/`createAdd`.
- IR checks should confirm original convolution ops are replaced and result types match the original output type.
