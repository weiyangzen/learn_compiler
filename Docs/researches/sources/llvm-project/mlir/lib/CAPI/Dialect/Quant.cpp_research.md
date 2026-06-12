# Research: sources/llvm-project/mlir/lib/CAPI/Dialect/Quant.cpp

## Purpose
This file registers Quant and exposes quantized type predicates, constructors, casts, storage/expressed type queries, and calibration values.

## Important APIs/data structures
The wrappers expose base `QuantizedType` queries/casts and concrete `AnyQuantizedType`, `UniformQuantizedType`, `UniformQuantizedPerAxisType`, `UniformQuantizedSubChannelType`, and `CalibratedQuantizedType` constructors/accessors. Exported/wrapped functions include `mlirTypeIsAQuantizedType`, `mlirQuantizedTypeGetSignedFlag`, `mlirQuantizedTypeGetExpressedType`, `mlirQuantizedTypeGetFlags`, `mlirQuantizedTypeIsSigned`, `mlirQuantizedTypeGetStorageType`, `mlirQuantizedTypeGetStorageTypeIntegralWidth`, `mlirQuantizedTypeIsCompatibleExpressedType`, `mlirQuantizedTypeGetQuantizedElementType`, `mlirQuantizedTypeCastFromStorageType`, `mlirQuantizedTypeCastToStorageType`, `mlirQuantizedTypeCastFromExpressedType`, `mlirQuantizedTypeCastToExpressedType`, `mlirQuantizedTypeCastExpressedToStorageType`, `mlirTypeIsAAnyQuantizedType`, `mlirAnyQuantizedTypeGetTypeID`, `mlirAnyQuantizedTypeGet`, `mlirAnyQuantizedTypeGetName`, `mlirTypeIsAUniformQuantizedType`, `mlirUniformQuantizedTypeGetTypeID`, `mlirUniformQuantizedTypeGet`, `mlirUniformQuantizedTypeGetName`, `mlirUniformQuantizedTypeGetScale`, `mlirUniformQuantizedTypeIsFixedPoint`, `mlirTypeIsAUniformQuantizedPerAxisType`, `mlirUniformQuantizedPerAxisTypeGetTypeID`, `mlirUniformQuantizedPerAxisTypeGet`, `mlirUniformQuantizedPerAxisTypeGetName`, `mlirUniformQuantizedPerAxisTypeGetNumDims`, `mlirUniformQuantizedPerAxisTypeGetScale`, `mlirUniformQuantizedPerAxisTypeGetQuantizedDimension`, `mlirUniformQuantizedPerAxisTypeIsFixedPoint`, `mlirTypeIsAUniformQuantizedSubChannelType`, `mlirUniformQuantizedSubChannelTypeGetTypeID`, `mlirUniformQuantizedSubChannelTypeGet`, `mlirUniformQuantizedSubChannelTypeGetName`, `mlirUniformQuantizedSubChannelTypeGetNumBlockSizes`, `mlirUniformQuantizedSubChannelTypeGetQuantizedDimension`, `mlirUniformQuantizedSubChannelTypeGetScales`, `mlirUniformQuantizedSubChannelTypeGetZeroPoints`, `mlirTypeIsACalibratedQuantizedType`, `mlirCalibratedQuantizedTypeGetTypeID`, `mlirCalibratedQuantizedTypeGet`, `mlirCalibratedQuantizedTypeGetName`, `mlirCalibratedQuantizedTypeGetMin`, and 1 more.

## Control Flow
C API calls unwrap opaque handles, cast or dyn_cast them to the expected C++ type, call the dialect factory/query/helper, and wrap the result back into C API handles. Most functions are straight-line wrappers with assertions or casts enforcing that the caller passed a handle of the documented kind.

## Dependencies
Direct includes are `mlir-c/Dialect/Quant.h`, `mlir-c/BuiltinAttributes.h`, `mlir/CAPI/Registration.h`, `mlir/Dialect/Quant/IR/Quant.h`, `mlir/Dialect/Quant/IR/QuantTypes.h`. The file depends on MLIR C API wrap/unwrap conventions, LLVM casting utilities where included, and the dialect C++ IR classes named by the wrappers.

## Integration Points
The file is compiled into its per-dialect C API library declared by `lib/CAPI/Dialect/CMakeLists.txt`. It is consumed by C bindings and other language bindings that need dialect registration plus selected dialect-specific type/attribute/helper APIs.

## Risks
Risks include C/C++ enum drift, unchecked casts on invalid opaque handles, mismatched array lengths from C callers, optional/null attribute handling, and ABI/API drift when the underlying dialect type or attribute signatures change. For callback-based interfaces, lifetime and destructor callback behavior are especially important.

## Test/build signals
Build should compile the corresponding `MLIRCAPI*` dialect library and link against the dialect implementation. Tests should register/load the dialect, construct each exposed type/attribute through the C API, query round-tripped fields, and cover invalid/null optional paths where the wrapper explicitly handles them.

