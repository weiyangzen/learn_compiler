# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/NVVM/CMakeLists.txt

## Purpose

This CMake file declares the NVVM dialect LLVM IR import and export translation libraries. It builds one library for importing LLVM NVPTX/NVVM intrinsics into MLIR NVVM dialect operations and another for exporting MLIR NVVM dialect operations and attributes to LLVM IR.

## Important APIs/data structures

The build API is `add_mlir_translation_library`. It defines `MLIRLLVMIRToNVVMTranslation` from `LLVMIRToNVVMTranslation.cpp` and `MLIRNVVMToLLVMIRTranslation` from `NVVMToLLVMIRTranslation.cpp`.

`LLVM_OPTIONAL_SOURCES` lists both C++ translation files. The export target has an explicit dependency on `MLIRNVVMConversionsIncGen`, reflecting generated conversion include usage in `NVVMToLLVMIRTranslation.cpp`.

## Control Flow

CMake records optional sources, creates the import target with LLVM Core and public links to `MLIRIR`, `MLIRNVVMDialect`, `MLIRSupport`, and `MLIRTargetLLVMIRImport`, then creates the export target with LLVM Core, the generated conversion dependency, and public links to dialect utilities, MLIR IR, LLVM dialect, NVVM dialect, support, and LLVM IR export support.

## Dependencies

Both targets depend on LLVM Core. The import target depends on the generic LLVM IR import support. The export target depends on `MLIRDialectUtils`, `MLIRLLVMDialect`, `MLIRNVVMDialect`, `MLIRTargetLLVMIRExport`, and generated NVVM conversion includes.

## Integration Points

Downstream import tools must link `MLIRLLVMIRToNVVMTranslation` to register `registerNVVMDialectImport`. Downstream export tools must link `MLIRNVVMToLLVMIRTranslation` to register `registerNVVMDialectTranslation`. The export target's generated include dependency is the build-system connection to TableGen-generated NVVM op lowerings.

## Risks

The import and export target names differ in prefix ordering, which can be easy to confuse. Missing or stale `MLIRNVVMConversionsIncGen` would break the export build. Any new generated includes added to the import side may require a new explicit dependency if existing transitive dependencies stop covering it.

## Test/build signals

The direct signal is successful CMake generation and compilation of both NVVM translation libraries. Functional tests should verify that import clients link the import target and export clients link the export target, and that generated NVVM conversion headers are available before compiling `NVVMToLLVMIRTranslation.cpp`.
