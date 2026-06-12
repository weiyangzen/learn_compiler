# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/LLVMIR/CMakeLists.txt

## Purpose

This CMake file declares the MLIR LLVM dialect import/export translation libraries. It separates LLVM IR to MLIR LLVM dialect import support from MLIR LLVM dialect to LLVM IR export support, while marking both source files as optional sources for the directory.

## Important APIs/data structures

The important build API is `add_mlir_translation_library`. It creates two targets: `MLIRLLVMIRToLLVMTranslation` from `LLVMIRToLLVMTranslation.cpp` and `MLIRLLVMToLLVMIRTranslation` from `LLVMToLLVMIRTranslation.cpp`.

`LLVM_OPTIONAL_SOURCES` lists both implementation files, allowing the directory-level CMake machinery to know about sources that are compiled into specific libraries rather than one aggregate target.

## Control Flow

CMake first records the optional sources. It then defines the import translation library with LLVM `Core` as a link component and public links to `MLIRIR`, `MLIRLLVMDialect`, `MLIRSupport`, and `MLIRTargetLLVMIRImport`. It defines the export translation library similarly, but links `MLIRTargetLLVMIRExport` instead of the import support library.

## Dependencies

Both targets depend on LLVM Core. Both expose MLIR IR, LLVM dialect, and support libraries publicly. The import target depends on the generic LLVM IR import infrastructure; the export target depends on generic LLVM IR export infrastructure.

## Integration Points

These libraries are the build-system entry points for the registration functions implemented in the paired C++ files: `registerLLVMDialectImport` and `registerLLVMDialectTranslation`. Downstream tools that want LLVM dialect import/export behavior must link the corresponding library.

## Risks

The two directions have similar names and adjacent sources, so accidental linkage to the wrong target can produce missing interface registrations at runtime. If generated conversion includes required by the C++ sources change their generating targets, this file may need explicit `DEPENDS`; currently it relies on existing dependency propagation.

## Test/build signals

The primary signal is that CMake can configure and build both translation libraries. Link failures would usually indicate missing MLIR support libraries or generated include dependencies. Runtime tests should ensure tools importing LLVM IR link `MLIRLLVMIRToLLVMTranslation`, while tools exporting LLVM dialect link `MLIRLLVMToLLVMIRTranslation`.
