# Research: sources/llvm-project/mlir/lib/Dialect/Quant/Utils/UniformSupport.cpp

## Purpose
This file implements utility conversions for uniform quantization, including expressed-to-quantized type conversion and dense floating-point attribute quantization for per-axis types.

## Important APIs/data structures
Important APIs include `ExpressedToQuantizedConverter::forInputType`, `ExpressedToQuantizedConverter::convert`, `UniformQuantizedPerAxisValueConverter::convert(Attribute)`, and `UniformQuantizedPerAxisValueConverter::convert(DenseFPElementsAttr)`. Key data structures are `TensorType`, `VectorType`, `ShapedType`, `FloatType`, `QuantizedType`, `UniformQuantizedValueConverter`, `DenseFPElementsAttr`, `DenseElementsAttr`, APFloat values, per-axis scales and zero points, and quantization dimension metadata.

## Control Flow
The expressed-to-quantized converter accepts primitive float types and shaped tensor/vector values with float elements, recording the original input type and expressed element type. Conversion then preserves ranked tensor, unranked tensor, or vector shape while replacing the element type with a Quant type, or returns the scalar Quant type when expressed types match. Per-axis value conversion accepts dense floating-point elements, validates that the quantization dimension size matches the number of scales, builds one per-axis scalar converter per chunk, computes chunk membership from flattened element order, and maps values to integer elements.

## Dependencies
The implementation depends on Quant uniform support declarations, builtin MLIR types and attributes, LLVM STL extras, and numeric accumulation/product utilities.

## Integration Points
These utilities are used by quantization flows that need to convert float-typed constants or container types into Quant storage representations before or during dialect conversion.

## Risks
Only float primitive element types are considered quantizable; non-float expressed types return unsupported. Sparse elements attributes are explicitly not handled. Per-axis dense conversion assumes a known dimension size and flattened chunk layout consistent with row-major dense element ordering.

## Test/build signals
Tests should cover scalar, ranked tensor, unranked tensor, and vector expressed type conversion; unsupported element types; dense per-axis conversion with matching and mismatching scale counts; quantization along different dimensions; and sparse attribute rejection.
