# Research: sources/llvm-project/mlir/test/lib/Dialect/Tosa/TosaTestPasses.cpp

## Purpose
This file defines a test pass that exercises TOSA quantization utility APIs through concrete rewrite patterns.

## Important APIs/Data Structures
Important patterns are `ConvertTosaNegateOp` and `ConvertTosaConv2DOp`. The pass is `TosaTestQuantUtilAPI`, registered under `tosa-test-quant-utils`. It uses `buildQTypeFromMinMax`, `computeMultiplierAndShift`, `createZeroPointTensor`, and `getConstTensorInt`.

## Control Flow
The pass runs greedy rewriting on a `func::FuncOp`. The negate pattern converts uint8 quantized negate to signed int8 through a rebuilt quantized type. The conv2d pattern rewrites quantized conv output to i32, computes rescale multiplier/shift, creates zero-point tensors, inserts `tosa.rescale`, and replaces the original op.

## Dependencies
It depends on Func, Tensor, TOSA IR, TOSA transform pass headers, TOSA quant utilities, builtin types, matchers, and greedy rewriting.

## Integration Points
`registerTosaTestQuantUtilAPIPass()` exposes the pass to test tools and validates utility functions used by broader TOSA legalization.

## Risks
The patterns only apply to ranked tensor and per-tensor quantized cases. Constant input matching for negate and quantization scale math are narrow test assumptions.

## Test and Build Signals
Build verifies quant utility API signatures. Lit tests run `tosa-test-quant-utils` and check rewritten TOSA IR, inserted constants, and rescale parameters.
