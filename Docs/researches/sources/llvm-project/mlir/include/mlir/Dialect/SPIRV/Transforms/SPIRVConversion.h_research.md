# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/Transforms/SPIRVConversion.h

## Purpose
Declares reusable SPIR-V dialect conversion utilities: type conversion, conversion target legality, builtin/func/vector rewrite patterns, memory addressing helpers, builtin/push-constant materialization, and native vector unrolling helpers.

## Important APIs/data structures
- `SPIRVSubByteTypeStorage` and `SPIRVConversionOptions` configure boolean width, float/scalar emulation, sub-byte packing, and index bitwidth.
- `SPIRVTypeConverter` maps builtin/function/memref types to SPIR-V-compatible types and exposes the target environment.
- `SPIRVConversionTarget` encapsulates legality checks driven by a `spirv::TargetEnvAttr`.
- Pattern population functions cover builtin `func` conversion and vector rewrites for function signatures/returns.
- Utility functions create builtin variables, push-constant loads, index linearization, and OpenCL/Vulkan-flavored element pointers.
- Vector helpers choose native vector shapes and unroll signatures/bodies.

## Control flow
A conversion pass constructs a `SPIRVTypeConverter` and `SPIRVConversionTarget` from a target environment, populates rewrite patterns, then runs dialect conversion. Lowering patterns call helper functions to materialize SPIR-V globals/access chains and linearize indices according to memref layout and target ABI.

## Dependencies
Depends on SPIR-V attributes/ops/types/target ABI, vector transform utilities, dialect conversion, greedy rewrite support, LLVM sets, and logical-result utilities.

## Integration points
Central to conversions from builtin, func, vector, memref, and higher-level dialects into SPIR-V. It also integrates with target environment attributes and storage-class/layout decisions for Vulkan versus OpenCL SPIR-V.

## Risks
- Emulation options change ABI-visible type layout; runtime code must agree with conversion options.
- `getElementPtr` assumes static-stride memref layout maps, so dynamic-stride inputs require fallback or failure.
- Native vector unrolling alters function signatures and bodies, so all callers and returns must be kept consistent.
- Target environment legality must be accurate or conversion may emit unsupported SPIR-V.

## Test/build signals
Tests should cover type conversion for bool/index/sub-byte/narrow scalar/unsupported float cases; func/vector rewrite behavior; Vulkan and OpenCL element pointer generation; builtin and push-constant globals; and conversion target rejection for unsupported capabilities.
