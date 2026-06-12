# Research: sources/llvm-project/mlir/unittests/Dialect/Linalg/InferConvolutionDimsTest.cpp

## Purpose
This test verifies `inferConvolutionDims` preserves semantic pairing between output image dimensions and filter loop dimensions, even when filter loop order is swapped in a generic op.

## Important APIs/Data Structures
Important pieces are `linalg::Conv2DOp`, `linalg::GenericOp`, `ConvolutionDimensions`, `inferConvolutionDims`, affine indexing maps, iterator types, and tensor `EmptyOp` operands.

## Control Flow
The fixture loads Arith, Linalg, Tensor, and Func dialects. `createConv2DOp` builds a canonical 2D convolution with input, filter, and output tensors. `createConv2DWithSwappedFilterLoops` builds an equivalent `linalg.generic` where reduction loops for kernel width and height are swapped. The test checks canonical inference first, then asserts the swapped generic reports `outputImage=[0,1]` and `filterLoop=[3,2]`.

## Dependencies
The file depends on Linalg IR/interfaces, Arith ops for the generic body, Tensor ops for operands, Func/Builtin modules, and GoogleTest.

## Integration Points
This targets Linalg analysis utilities used by transformations that need convolution dimension classification.

## Risks
Sorting output dimensions independently from paired filter dimensions can corrupt semantic pairing. Non-square kernels make this bug observable.

## Test/Build Signals
Passing assertions indicate convolution dimension inference respects indexing-map relationships rather than only loop order.
