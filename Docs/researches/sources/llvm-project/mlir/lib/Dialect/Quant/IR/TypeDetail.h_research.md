# Research: sources/llvm-project/mlir/lib/Dialect/Quant/IR/TypeDetail.h

## Purpose
This private header defines the storage classes and uniquing keys for Quant dialect types.

## Important APIs/data structures
Important data structures include `QuantizedTypeStorage`, `AnyQuantizedTypeStorage`, `UniformQuantizedTypeStorage`, `UniformQuantizedPerAxisTypeStorage`, `UniformQuantizedSubChannelTypeStorage`, and `CalibratedQuantizedTypeStorage`. Each specialized storage defines a `KeyTy`, equality, hash, and `construct` function for MLIR `TypeStorageAllocator`.

## Control Flow
MLIR type uniquing calls each storage class's `hashKey`, equality operator, and `construct` method. Per-axis construction copies scale and zero-point arrays into the allocator. Sub-channel construction stores dense scale and zero-point attributes and allocator-copies dimension/block-size arrays. Calibrated storage initializes the base quantized storage with no storage type and min/max calibration values.

## Dependencies
The header depends on builtin attributes/types, MLIR type support, LLVM dense maps, hashing, and bit casting.

## Integration Points
`QuantTypes.cpp` relies on these storage layouts for accessors and constructors. Parser, bytecode, and transformations indirectly depend on stable key equality and hashing so structurally identical Quant types unique to the same MLIR type instance.

## Risks
Hashing floating-point values by bit pattern means numerically equal but bit-distinct values, such as different NaN payloads or signed zeros, can unique differently. Per-axis hash computation bit-casts the scale array data and must stay consistent with stored double layout. Calibrated hash code bit-casts into `double`-typed temporaries despite storing into `int64_t`, a suspicious implementation detail worth watching in compiler diagnostics and tests.

## Test/build signals
Tests should cover type uniquing for equal and unequal flags, storage bounds, scale/zero-point arrays, sub-channel dense attributes, block-size metadata, and calibrated ranges. Build signals include successful compilation of all Quant type constructors that reference these storage classes.
