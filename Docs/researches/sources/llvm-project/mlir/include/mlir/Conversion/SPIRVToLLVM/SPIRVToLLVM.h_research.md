# Research: sources/llvm-project/mlir/include/mlir/Conversion/SPIRVToLLVM/SPIRVToLLVM.h

## Purpose

`SPIRVToLLVM.h` declares the core pattern and type-conversion APIs for lowering SPIR-V dialect IR to the LLVM dialect.

## Important APIs and Data Structures

The template `SPIRVToLLVMConversion<SPIRVOp>` derives from `OpConversionPattern<SPIRVOp>` and standardizes construction with an `LLVMTypeConverter`. Public functions include `encodeBindAttribute(ModuleOp)`, `populateSPIRVToLLVMTypeConversion(LLVMTypeConverter &, spirv::ClientAPI)`, `populateSPIRVToLLVMConversionPatterns(...)`, `populateSPIRVToLLVMFunctionConversionPatterns(...)`, and `populateSPIRVToLLVMModuleConversionPatterns(...)`.

## Control Flow

Clients configure an `LLVMTypeConverter` with SPIR-V-specific conversions, populate operation/function/module rewrite patterns, optionally encode descriptor set and binding attributes into global names, and run dialect conversion on a module.

## Dependencies

The header includes `mlir/Transforms/DialectConversion.h` and `mlir/Dialect/SPIRV/IR/SPIRVEnums.h`. It depends on SPIR-V operations and enums, LLVM dialect type conversion, rewrite patterns, `MLIRContext`, and `ModuleOp`.

## Integration Points

This is the implementation-facing API behind the SPIR-V-to-LLVM pass declared in `SPIRVToLLVMPass.h`. It also integrates with common SPIR-V attribute mapping and with host/module conversion paths.

## Risks

Address-space mapping depends on `spirv::ClientAPI`; a wrong setting can corrupt memory ABI. Descriptor set/binding name encoding changes symbol names and must remain stable for downstream linkage. Function and module patterns must agree with type conversion or conversion legality will fail.

## Test and Build Signals

Build signals include compiling templated conversion patterns and type-converter extensions. Test signals include full-module SPIR-V-to-LLVM lowering, correct function signature conversion, global variable binding-name encoding, and client-API-specific address spaces.
