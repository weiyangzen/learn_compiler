# Research: sources/llvm-project/mlir/include/mlir/Dialect/Quant/IR/QuantTypes.h

## Purpose
Defines the public C++ type hierarchy for Quant dialect quantized types.

## Important APIs/Data Structures
Core base type `QuantizedType` stores flags, storage type, expressed type, storage min/max, compatibility checks, and casts among expressed, storage, and quantized container types. Derived types are `AnyQuantizedType`, `UniformQuantizedType`, `UniformQuantizedPerAxisType`, `UniformQuantizedSubChannelType`, and `CalibratedQuantizedType`. `QuantizationFlags::Signed` controls signed storage interpretation.

## Control Flow
Construction flows through `get` or checked `getChecked` plus `verifyInvariants`. Conversion helpers transform scalar/vector/tensor containers by replacing element types when compatible.

## Dependencies
Depends on MLIR attributes, builders, builtin types, dialect/type APIs, op definitions, and LLVM math helpers.

## Integration Points
Used by Quant ops, bytecode, utilities, fake-quant conversion, and transforms that normalize or strip quantized types.

## Risks
Storage bit width is capped at 32 bits. Bounds, signedness, scale/zero-point arrays, block dimensions, and dense scale/zero tensors must stay consistent. The base class hides generic `Type` integer/float predicates to force callers through storage/expressed accessors.

## Test/Build Signals
Compile-time coverage comes from Quant IR implementation. Unit/IR tests should construct checked and unchecked variants, verify bad invariants, round-trip text/bytecode, and test casts between expressed/storage/quantized tensor forms.
