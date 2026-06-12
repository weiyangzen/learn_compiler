# Research: sources/llvm-project/mlir/include/mlir/Conversion/SPIRVToLLVM/SPIRVToLLVMPass.h

## Purpose

This header exposes generated pass declarations for SPIR-V-to-LLVM lowering and host-code lowering to LLVM.

## Important APIs and Data Structures

The file selects `GEN_PASS_DECL_LOWERHOSTCODETOLLVMPASS` and `GEN_PASS_DECL_CONVERTSPIRVTOLLVMPASS`. It includes SPIR-V enums because pass options include `spirv::ClientAPI` in `Passes.td`.

## Control Flow

Pass clients include the header to construct/register the generated passes. `convert-spirv-to-llvm` is a `ModuleOp` pass with a `client-api` option used to derive storage-class-to-address-space mapping.

## Dependencies

Direct dependencies are `<memory>`, `mlir/Dialect/SPIRV/IR/SPIRVEnums.h`, and generated pass declarations. Semantic dependencies include SPIR-V, LLVM dialect, module-level pass infrastructure, and host-code lowering support.

## Integration Points

The generated pass declarations wrap the conversion APIs in `SPIRVToLLVM.h` and are used by conversion pipelines and command-line tools.

## Risks

Macro names must match `Passes.td`. The `client-api` option is ABI-sensitive because it controls address-space mapping. Host-code lowering and SPIR-V lowering must be sequenced with compatible module structure.

## Test and Build Signals

Build signals include generated pass declaration availability and enum option compilation. Test signals include command-line `convert-spirv-to-llvm` with `Unknown`, `OpenCL`, `Vulkan`, `Metal`, and `WebGPU` client settings.
