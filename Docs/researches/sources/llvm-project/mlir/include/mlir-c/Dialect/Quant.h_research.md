# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/Quant.h

## Purpose
This header declares C registration and type APIs for the Quant dialect.

## Important APIs/Data Structures
It registers `quant`/`quant` and exposes the base quantized-type API plus AnyQuantized, UniformQuantized, UniformQuantizedPerAxis, UniformQuantizedSubChannel, and CalibratedQuantized types. APIs cover signed flags, storage/expressed types, storage ranges, casts between storage/expressed/quantized forms, scales, zero points, quantized dimensions, block sizes, and calibration min/max.

## Control Flow
C clients register/load the dialect, create quantized types from storage and expressed type parameters, query quantization metadata, and derive related storage or expressed types through cast helpers. Per-axis and sub-channel constructors consume parallel arrays or dense attributes for scale/zero-point information.

## Dependencies
Dependencies are `mlir-c/IR.h`.

## Integration Points
It integrates quantization metadata into type construction and analysis from C clients, especially pipelines that need to represent uniform and calibrated quantized tensors.

## Risks
Risks include invalid storage range/bitwidth combinations, mismatched scale and zero-point array lengths, invalid quantized dimensions, and null returns from cast helpers when candidate types are incompatible.

## Test/Build Signals
Build signals are exported declarations and dialect-registration macro expansion. Tests should cover each quantized type family, signedness/range helpers, per-axis metadata access, and invalid cast behavior.
