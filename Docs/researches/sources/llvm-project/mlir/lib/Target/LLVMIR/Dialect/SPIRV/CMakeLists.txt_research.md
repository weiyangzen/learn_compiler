# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/SPIRV/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRSPIRVToLLVMIRTranslation` library. In this subset, the library provides registration support for SPIR-V dialect participation in the LLVM IR translation setup.

## Important APIs/data structures

- `add_mlir_translation_library(MLIRSPIRVToLLVMIRTranslation ...)` declares the target.
- `SPIRVToLLVMIRTranslation.cpp` is the only source.
- The target publicly links MLIR IR, LLVM dialect, SPIR-V dialect, support, and generic LLVM IR export libraries.

## Control Flow

CMake creates the translation target, links LLVM `Core`, and exposes the MLIR libraries needed by the implementation and downstream translation tools. No generated conversion include is declared for this SPIR-V file.

## Dependencies

The direct dependencies are `MLIRIR`, `MLIRLLVMDialect`, `MLIRSPIRVDialect`, `MLIRSupport`, and `MLIRTargetLLVMIRExport`, with LLVM `Core`.

## Integration Points

Translation drivers can link this target to access `registerSPIRVDialectTranslation`, which inserts the SPIR-V dialect into the registry. The target fits into the same library family as ROCDL, VCIX, XeVM, and Ptr translation libraries.

## Risks

Because the implementation only registers the dialect, not a conversion interface, users expecting operation export from SPIR-V to LLVM IR may still need prior lowering or additional translation support elsewhere. Dependency drift would be visible as build failures if future implementation expands.

## Test/build signals

Successful compilation validates the target. Runtime checks should verify that registering this library makes the SPIR-V dialect available in an MLIR context used by LLVM IR translation, while unsupported SPIR-V operations are rejected or lowered before export.
