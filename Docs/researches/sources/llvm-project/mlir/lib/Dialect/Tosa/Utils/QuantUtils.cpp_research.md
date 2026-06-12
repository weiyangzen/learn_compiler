# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Utils/QuantUtils.cpp

## Purpose
Implements TOSA quantization utility functions. It computes fixed-point multipliers and shifts, builds quantization attributes for convolution, matmul, unary, and pad operations, derives quantized types from min/max attributes, and exposes storage element types for quantized values.

## Important APIs/data structures
- `computeMultiplierAndShift` supports 16-bit and 32-bit scale regimes.
- `getConvZeroPoints` extracts quantized zero points from input and weight types.
- `createZPsAsConst` creates zero-point tensor constants.
- `buildConvOpQuantizationAttr`, `buildMatMulOpQuantizationAttr`, `buildUnaryOpQuantizationAttr`, and `buildPadOpQuantizationAttr` build TOSA quantization attrs.
- `buildConvOpResultTypeInfo`, `buildQTypeFromMinMax`, `buildQTypeAttrFromMinMax`, and `getStorageElementTypeFromQuantized` support type construction.

## Control Flow
Multiplier computation decomposes a scale with `frexp`, rounds the mantissa into a fixed-width integer, converts exponent into a TOSA right shift, caps excessive shifts, and rejects shifts below the TOSA minimum. Attribute builders inspect shaped operand types, assert all-or-none quantization consistency, extract zero points, and return null when operands are not quantized. Min/max type building supports per-tensor and per-axis cases.

## Dependencies
Depends on TOSA quant utility headers, MLIR quantization types and converters, shaped types, builders, attributes, and generated TOSA quantization attributes.

## Integration Points
Used by TOSA op builders, lowerings, and import paths that need to materialize quantization metadata from quantized tensor types or fake-quant min/max annotations.

## Risks
Several helpers use assertions for quantization consistency, so malformed mixed quantized/non-quantized operands may assert in debug builds. `buildQTypeFromMinMax` appears to use the first min/max pair for per-axis type construction, so callers must validate expected semantics carefully. Scale computation assumes positive, finite scales.

## Test/build signals
Tests should cover 16-bit and 32-bit multiplier regimes, shift clipping, floating and quantized zero-point creation, per-tensor and per-axis convolution weights, matmul and unary all-or-none quantization, min/max type construction, and unsigned storage element recovery.
