# Research: sources/llvm-project/mlir/lib/Conversion/TosaToLinalg/TosaToLinalgNamed.cpp

## Purpose
This file lowers high-level TOSA neural-network and data-movement operations to Linalg named ops when those named ops preserve structure better than generic loops. It handles convolutions, depthwise convolution, matmul, max/average pooling, and transpose.

## Important APIs/data structures
The exported API is `mlir::tosa::populateTosaToLinalgNamedConversionPatterns`. Core pattern classes include templated `ConvConverter`, `DepthwiseConvConverter`, `MatMulConverter`, `MaxPool2dConverter`, `AvgPool2dConverter`, and `TransposeConverter`. Helpers include `applyPad`, `linalgBroadcastAndMaybeExt`, `inferDynamicDimsForConv`, `getConvOrPoolOutputDim`, and `createDepthwiseConvCollapseMap`.

## Control Flow
Convolution patterns validate static weight/bias shapes and static zero points, infer dynamic output dimensions, pad inputs, optionally transpose kernels, broadcast bias, and create either standard or quantized named Linalg convolution ops. Depthwise convolution adapts TOSA's layout to Linalg's shape expectations, including collapse/expand handling. Matmul creates batch matmul or quantized batch matmul depending on zero points. Pooling patterns build padded inputs, initialized outputs, named pooling operations, and for average pooling add normalization and quantized scaling logic. Transpose converts a static TOSA permutation into `linalg::TransposeOp`.

## Dependencies
The file uses Arith, Linalg, Math, Tensor, TOSA IR, TOSA conversion utilities, reshape utilities, pattern rewriting, and dialect conversion.

## Integration Points
The named pass marks only named-op-friendly TOSA operations illegal and calls this population function before the broader generic TOSA-to-Linalg pass. `TosaToLinalgNamedOptions::preferConv2DKernelLayoutHWCF` selects the Conv2D kernel layout and therefore the concrete named Linalg op.

## Risks
Static shape and static zero-point requirements are deliberate limitations. Layout transposes can introduce extra TOSA ops that must be folded or lowered later. Pooling and quantization paths are sensitive to element type, NaN behavior, signedness, and accumulator/result type mismatches.

## Test/build signals
Tests should verify Conv2D layout-option behavior, Conv3D kernel transposition, quantized and non-quantized paths, depthwise shape collapse/expand, dynamic output dimensions, max-pool NaN ignore/propagate behavior, average-pool normalization, and transpose permutation correctness.
