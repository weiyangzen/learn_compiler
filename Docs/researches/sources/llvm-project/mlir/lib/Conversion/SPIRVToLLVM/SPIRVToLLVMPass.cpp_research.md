# Research: sources/llvm-project/mlir/lib/Conversion/SPIRVToLLVM/SPIRVToLLVMPass.cpp

## Purpose
This file implements the pass that converts SPIR-V dialect operations in a module to LLVM dialect operations.

## Important APIs/data structures
The pass class is `ConvertSPIRVToLLVMPass`, derived from generated `ConvertSPIRVToLLVMPassBase`. It uses `LowerToLLVMOptions`, `LLVMTypeConverter`, `ConversionTarget`, and the SPIR-V-to-LLVM population APIs.

## Control Flow
`runOnOperation` creates LLVM lowering options and a type converter, runs `encodeBindAttribute` on the module, populates type, module, operation, and function conversion patterns, marks the SPIR-V dialect illegal and LLVM dialect legal, warns for unsupported non-OpenCL client address-space mappings, keeps `ModuleOp` legal, and applies partial conversion.

## Dependencies
The pass depends on LLVM common conversion, SPIRVToLLVM APIs, LLVM dialect, SPIR-V dialect/enums, pass infrastructure, and generated pass definitions.

## Integration Points
This is the pipeline entry point for converting SPIR-V modules/functions/globals into LLVM dialect. It delegates detailed lowering to `SPIRVToLLVM.cpp` and attribute handling to `encodeBindAttribute`.

## Risks
Address-space mapping is only implemented for OpenCL and unknown/default cases; other clients emit a warning and can lose storage-class specificity. Because SPIR-V is marked illegal, unsupported operations cause pass failure.

## Test/build signals
Tests should run the pass on modules containing globals with descriptor/binding attributes, functions, structured control flow, and operations from each registered pattern family. Build requires generated pass declarations and the linked `MLIRSPIRVToLLVM` library.
