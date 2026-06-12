# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/Utils/QuantUtils.h

## Purpose
Declares numerical and quantization helper APIs for constructing TOSA quantization attributes, constants, and quantized result types.

## Important APIs/Data Structures
`computeMultiplierAndShift` converts a floating-point scale into integer multiplier and shift values for 16- or 32-bit scaling. `getConstTensorInt` builds a one-dimensional `tosa.const` tensor for `int8_t`, `int16_t`, or `int32_t` vectors.

Builder APIs construct `ConvOpQuantizationAttr`, zero-point constants, `MatMulOpQuantizationAttr`, `UnaryOpQuantizationAttr`, `PadOpQuantizationAttr`, convolution result type information, quantized types from min/max attributes, type attributes from min/max attributes, and storage element types from MLIR quantized types.

## Control Flow
Most functions are declarations implemented elsewhere. The template `getConstTensorInt` asserts a non-empty supported integer vector, builds the element and ranked tensor type, creates a dense elements attribute, emits a `tosa::ConstOp`, and returns its result.

## Dependencies
Depends on `TosaOps.h` for generated TOSA operations and quantization attributes, plus MLIR quant dialect fake-quant and uniform quantization utilities.

## Integration Points
Used by TOSA builders declared in operation TableGen files, lowering patterns that materialize zero points and multipliers, and tests for quantization utility APIs. `buildQTypeFromMinMax` and related APIs connect frontend quantization metadata to MLIR quantized types accepted by TOSA.

## Risks
Quantization helpers encode numerical contracts. Incorrect multiplier/shift computation or zero-point extraction can silently change model accuracy. `getConstTensorInt` only supports three signed integer host types and asserts on empty vectors, so callers must validate inputs before use in non-asserting builds.

## Test/Build Signals
Build signals include linkage of declared helper implementations. Behavioral signals include quantization unit tests, `createTosaTestQuantUtilAPIPass`, lowering tests for conv/matmul/pad/unary quant attrs, and golden tests for rescale multiplier/shift values.
