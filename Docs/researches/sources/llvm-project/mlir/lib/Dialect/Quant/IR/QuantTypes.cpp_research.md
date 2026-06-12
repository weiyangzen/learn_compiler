# Research: sources/llvm-project/mlir/lib/Dialect/Quant/IR/QuantTypes.cpp

## Purpose
This file implements Quant type constructors, invariant verification, accessors, and helper conversions between expressed, storage, and quantized container types.

## Important APIs/data structures
Important APIs include `QuantizedType::verifyInvariants`, flag/storage/expressed accessors, `hasStorageTypeBounds`, `getStorageTypeIntegralWidth`, `isCompatibleExpressedType`, `getQuantizedElementType`, cast helpers between storage and expressed types, and `get/getChecked/verifyInvariants` for `AnyQuantizedType`, `UniformQuantizedType`, `UniformQuantizedPerAxisType`, `UniformQuantizedSubChannelType`, and `CalibratedQuantizedType`. Important data structures are type storage impls from `TypeDetail.h`, `QuantStorageTypeInterface`, `DenseElementsAttr`, APFloat/APInt values, tensor/vector container types, and quantization flags.

## Control Flow
Base quantized verification requires the storage type to implement `QuantStorageTypeInterface`, checks storage bit width, derives signed/unsigned default bounds, and validates explicit min/max. Specialized types then add requirements: any/uniform/calibrated expressed types must be floating point where present or required, uniform scales must fit expressed float semantics, per-axis scales and zero points must have equal counts and nonnegative axis, sub-channel scale/zero-point tensors must match expressed/storage element types and shapes, and block sizes/dimensions must be valid. Container conversion helpers preserve ranked tensor, unranked tensor, or vector shapes while swapping element types.

## Dependencies
The implementation depends on Quant public types, private type storage detail, Quant dialect declarations, MLIR builtin types/context, and `QuantStorageTypeInterface`.

## Integration Points
These type methods underpin Quant parser/printer, verifier logic in `QuantOps.cpp`, transforms that normalize or strip Quant types, and utility converters that materialize quantized constants. The cast helpers are used wherever Quant operations need corresponding storage or expressed container types.

## Risks
Scale range checks use double conversion against expressed float semantics and may miss subtle APFloat representation distinctions. `hasStorageTypeBounds` assumes storage types implement `QuantStorageTypeInterface`, consistent with invariant verification. `UniformQuantizedSubChannelType::verifyInvariants` reports quantized dimension/block-size count errors but its diagnostic text uses scale/zero-point sizes, which can be confusing.

## Test/build signals
Tests should cover invalid storage widths/bounds, signed versus unsigned defaults, non-float expressed types, out-of-range scales, mismatched per-axis scale/zero-point counts, invalid sub-channel dense element types/shapes/block sizes, calibrated min/max ordering, and container cast helper behavior for tensors and vectors.
