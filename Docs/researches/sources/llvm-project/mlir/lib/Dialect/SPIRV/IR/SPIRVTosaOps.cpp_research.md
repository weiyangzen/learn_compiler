# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/SPIRVTosaOps.cpp

## Purpose
This file implements custom assembly support and verifiers for SPIR-V TOSA extension operations that use `spirv::TensorArmType` shapes.

## Important APIs/data structures
Public custom formatters are `parseSPIRV_I32_1DArmTensor` and `printSPIRV_I32_1DArmTensor`. Verifier helpers include `verifyPool2DOutputDim`, `verifyPool2DOp`, `verifyConvolutionOutputDim`, `verifyTransposeConvolutionOutputDim`, `verifyConv2DOutputShape`, `verifyConv3DOutputShape`, `verifyDepthwiseConv2DOutputShape`, `verifyTransposeConv2DOutputShape`, and `verifyConcatOutputShape`. Op verifiers are implemented for TOSA pool, convolution, transpose convolution, concat, and select ops.

## Control Flow
The custom parser reads a square-bracketed comma-separated list of i32 values and stores it as a 1-D ARM tensor dense integer attribute. Shape verifiers skip checks when ranks or relevant dimensions are dynamic. For static dimensions, they recompute expected output sizes from TOSA formulas for pooling and convolution, check divisibility where required, and compare against result shapes. `TosaSelectOp::verify` checks equal ranks, pairwise broadcastability of condition/true/false inputs, and equality between broadcasted input shape and result shape.

## Dependencies
It depends on `SPIRVOps.h`, LLVM STL extras, LLVM interleaved printing support, and standard `<algorithm>`.

## Integration Points
Generated SPIR-V TOSA op definitions call these custom parser/printer/verifier functions. The code integrates SPIR-V ARM tensor types with TOSA-style shape rules while remaining inside the SPIR-V dialect namespace.

## Risks
Shape formulas are easy to get wrong and must match the TOSA/SPIR-V extension contract exactly. Dynamic shapes intentionally bypass checks, so invalid relationships may only be caught later. Several helpers assume rank layouts such as NHWC, NDHWC, and kernel layout conventions encoded by fixed dimension indices.

## Test/build signals
Build validates that generated TOSA op declarations match these custom methods. Tests should cover valid and invalid static shapes for avg/max pool, 2D/3D/depthwise/transpose convolutions, concat along each axis, select broadcasting, dynamic-shape bypasses, and round-trip parsing for i32 ARM tensor attributes.
