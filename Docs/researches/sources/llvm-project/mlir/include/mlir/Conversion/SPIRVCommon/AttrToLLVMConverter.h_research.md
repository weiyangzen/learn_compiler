# Research: sources/llvm-project/mlir/include/mlir/Conversion/SPIRVCommon/AttrToLLVMConverter.h

## Purpose

This header declares a shared utility for mapping SPIR-V attributes to LLVM conversion concepts, specifically storage classes to LLVM address spaces.

## Important APIs and Data Structures

The sole API is `storageClassToAddressSpace(spirv::ClientAPI clientAPI, spirv::StorageClass storageClass)`. It uses `spirv::ClientAPI` and `spirv::StorageClass` from SPIR-V enum definitions and returns an unsigned LLVM address-space number.

## Control Flow

SPIR-V-to-LLVM conversion code calls the utility when translating pointer-like types or memory objects. The selected client API controls how SPIR-V storage classes are interpreted for address-space mapping.

## Dependencies

The header includes `mlir/Dialect/SPIRV/IR/SPIRVEnums.h`. It semantically depends on SPIR-V target/client API conventions and LLVM address-space encoding expected by downstream lowering.

## Integration Points

The utility is used by SPIR-V-to-LLVM type conversion and pattern conversion code, including APIs declared in `SPIRVToLLVM.h` that accept a `ClientAPI` for address-space mapping.

## Risks

Incorrect mapping changes memory semantics and ABI expectations for clients such as Vulkan, OpenCL, Metal, or WebGPU. The `Unknown` client API default must be handled conservatively to avoid silently producing target-invalid pointers.

## Test and Build Signals

Build signals include successful inclusion with SPIR-V enum definitions. Test signals include SPIR-V-to-LLVM conversions producing expected LLVM pointer address spaces for each supported client API and storage class.
