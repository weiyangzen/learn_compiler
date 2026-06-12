# Research: sources/llvm-project/mlir/lib/Target/SPIRV/Target.cpp

## Purpose
This file implements the SPIR-V external target interface for GPU binary compilation. It attaches a `gpu::TargetAttrInterface` model to `spirv::TargetEnvAttr`, allowing GPU modules containing SPIR-V modules to be serialized into GPU object attributes.

## Important APIs/data structures
The central type is the private `SPIRVTargetAttrImpl`, a fallback model for `gpu::TargetAttrInterface`. Its `serializeToObject` method returns `std::optional<gpu::SerializedObject>`, and `createObject` packages serialized bytes into a `gpu::ObjectAttr`. Registration entry points are `registerSPIRVTargetInterfaceExternalModels(DialectRegistry &)` and the `MLIRContext &` overload.

## Control Flow
Registration appends a dialect extension for `spirv::SPIRVDialect` and attaches the interface implementation to `spirv::TargetEnvAttr`. Serialization validates that the incoming operation is a `gpu::GPUModuleOp`, selects the first nested `spirv::ModuleOp`, calls `spirv::serialize`, copies the `uint32_t` binary words into a `SmallVector<char>`, erases the SPIR-V module, and returns the byte object. Object creation reads the compilation target from `gpu::TargetOptions` and builds a `gpu::ObjectAttr` with the serialized data as a string attribute.

## Dependencies
The implementation depends on the GPU dialect target interface, SPIR-V dialect attributes and ops, SPIR-V serialization, MLIR builders, and C library byte-copy helpers.

## Integration Points
This is the bridge between SPIR-V lowering and GPU binary packaging. Consumers use it through the GPU target attribute interface, not by calling `SPIRVTargetAttrImpl` directly.

## Risks
Only the first nested `spirv.module` is serialized. `serializeToObject` mutates IR by erasing the serialized SPIR-V module. Non-`gpu.module` inputs emit an error, and an empty GPU module returns `std::nullopt` without an error.

## Test/build signals
Build coverage comes from SPIR-V target library compilation. Runtime signals are GPU serialization tests that expect a `gpu.binary` object containing SPIR-V bytes and tests that verify invalid module shapes are rejected.
