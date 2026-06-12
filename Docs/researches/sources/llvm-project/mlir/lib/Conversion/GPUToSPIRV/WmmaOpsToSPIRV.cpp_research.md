# Research: sources/llvm-project/mlir/lib/Conversion/GPUToSPIRV/WmmaOpsToSPIRV.cpp

## Purpose
This file lowers GPU subgroup MMA operations to SPIR-V KHR cooperative matrix operations and registers MMA matrix type conversion to `spirv::CooperativeMatrixType`.

## Important APIs/data structures
Important helpers include `createElementwiseOp`, `allOperandsHaveSameCoopMatrixType`, `hasSignedIntegerElementType`, and `getSignedCoopMatrixOperands`. Patterns include constant, extract, insert, default elementwise, scalar-multiply elementwise, KHR cooperative matrix load/store, and KHR matrix multiply-add conversions. Public APIs are `populateGpuWMMAToSPIRVCoopMatrixKHRConversionPatterns` and `populateMMAToSPIRVCoopMatrixTypeConversion`.

## Control Flow
Type conversion maps `gpu::MMAMatrixType` shape, element type, and operand role to a subgroup-scoped cooperative matrix with MatrixA, MatrixB, or accumulator use. Constants become `spirv.CompositeConstructOp`. Extract/insert require constant indices and map to composite extract/insert. Elementwise operations use cooperative matrix arithmetic when directly supported; matrix-times-scalar multiplication receives higher pattern benefit and recognizes splat constant matrices. Loads/stores compute SPIR-V element pointers and emit KHR cooperative matrix load/store with row/column layout. Compute emits `KHRCooperativeMatrixMulAddOp` with signed operand flags.

## Dependencies
The file depends on GPU dialect MMA ops, SPIR-V dialect KHR cooperative matrix types/ops, SPIR-V conversion utilities, target ABI helpers, and type utilities.

## Integration Points
`GPUToSPIRVPass.cpp` registers this file's type and rewrite patterns before full conversion. It extends generic GPU-to-SPIRV conversion with cooperative matrix support.

## Risks
Extract/insert only accept constant indices. Scalar multiplication detection depends on converted constant matrices becoming composite constructs. Signedness flags rely on integer element type sign information. Unsupported elementwise op kinds fail conversion.

## Test/build signals
Tests should cover A/B/C/result type conversion, signed integer matrix operands, load/store layouts and strides, matrix-times-scalar priority, constant index failures, and unsupported elementwise operations.
