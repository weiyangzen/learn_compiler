# Research: sources/llvm-project/mlir/lib/Conversion/GPUCommon/AttrToSPIRVConverter.cpp

## Purpose
This file defines GPU address-space attribute conversion helpers for SPIR-V-oriented lowering. It maps GPU dialect memory spaces to SPIR-V storage classes.

## Important APIs/data structures
The exported API is `mlir::gpu::addressSpaceToStorageClass(gpu::AddressSpace addressSpace)`. It returns a `spirv::StorageClass` for each `gpu::AddressSpace` enumerator.

## Control flow
The function uses a switch over GPU address spaces. `Global` maps to `CrossWorkgroup`, `Workgroup` maps to `Workgroup`, `Private` maps to `Private`, and `Constant` maps to `UniformConstant`. The switch is exhaustive for the handled enum values and ends in `llvm_unreachable` for invalid input.

## Dependencies
The implementation depends on the GPU dialect address-space enum and SPIR-V attribute/conversion declarations. It is intentionally small so other conversion targets can reuse the mapping.

## Integration points
`GPUToLLVMSPV.cpp` uses this mapping indirectly to convert GPU memory spaces into OpenCL-compatible numeric address spaces through SPIR-V storage-class helpers. Other GPU-to-SPIR-V or GPU-to-LLVM-SPV flows can share the same canonical mapping.

## Risks
Adding a new GPU address space requires updating this switch. The chosen `Constant` mapping to `UniformConstant` is target-semantic, so downstream consumers must agree with that SPIR-V interpretation.

## Test/build signals
Build coverage verifies the enum mappings compile against current GPU and SPIR-V dialect definitions. Behavioral tests should exercise memory-space conversions for global, workgroup, private, and constant memrefs through a GPU-to-SPIR-V-related lowering path.
