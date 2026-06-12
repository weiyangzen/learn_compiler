# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/ROCDL/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRROCDLToLLVMIRTranslation` library, which exports MLIR ROCDL dialect operations and attributes to LLVM IR.

## Important APIs/data structures

- `add_mlir_translation_library(MLIRROCDLToLLVMIRTranslation ...)` declares the translation target.
- `ROCDLToLLVMIRTranslation.cpp` is the implementation source.
- `DEPENDS MLIRROCDLConversionsIncGen` ensures generated ROCDL conversion code is available before compilation.

## Control Flow

CMake creates the translation library, establishes the generated conversion include dependency, links LLVM `Core`, and exposes MLIR IR, LLVM dialect, ROCDL dialect, support, and LLVM IR export libraries to downstream users.

## Dependencies

The target links `MLIRIR`, `MLIRLLVMDialect`, `MLIRROCDLDialect`, `MLIRSupport`, and `MLIRTargetLLVMIRExport`. The generated `MLIRROCDLConversionsIncGen` dependency matches the implementation's inclusion of `ROCDLConversions.inc`.

## Integration Points

Consumers that register ROCDL export depend on this library to obtain `registerROCDLDialectTranslation`. The dependency on generated conversions is the bridge between TableGen-described ROCDL intrinsics and the C++ dialect interface.

## Risks

If generated conversion definitions are renamed or moved, this target will fail at build time. If the implementation starts using additional LLVM components beyond `Core`, missing link components may surface only in some build configurations.

## Test/build signals

The primary build signal is successful generation and compilation of `ROCDLConversions.inc` into `MLIRROCDLToLLVMIRTranslation`. Functional signals include ROCDL translation tests for generated intrinsic calls and kernel/function attributes such as workgroup size, waves-per-EU, and AMDGPU memory metadata.
