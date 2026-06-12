# Research: sources/llvm-project/mlir/lib/CAPI/Target/CMakeLists.txt

## Purpose
This CMake file defines C API target translation libraries for LLVM IR and SMT-LIB export.

## Important APIs/data structures
It declares `MLIRCAPITarget` from `LLVMIR.cpp` and `MLIRCAPIExportSMTLIB` from `ExportSMTLIB.cpp` using `add_mlir_upstream_c_api_library`. `MLIRCAPITarget` links LLVM `Core` plus MLIR LLVM IR translation and support libraries. `MLIRCAPIExportSMTLIB` links `MLIRCAPIIR` and `MLIRExportSMTLIB`.

## Control Flow
CMake creates two partial-source-intended C API libraries. The LLVM IR target library compiles and links translation/type translator wrappers, while the SMT-LIB library compiles and links the SMT export wrapper.

## Dependencies
The LLVM IR library depends on LLVM Core, `MLIRToLLVMIRTranslationRegistration`, `MLIRCAPIIR`, `MLIRLLVMToLLVMIRTranslation`, `MLIRLLVMIRToLLVMTranslation`, and `MLIRSupport`. The SMT-LIB library depends on core C API IR and the MLIR SMT export library.

## Integration Points
These targets expose target-specific exports to C clients. They sit above `MLIRCAPIIR` and below external embedders that need to translate MLIR modules to LLVM IR text/modules or SMT-LIB text.

## Risks
Target translation libraries require the appropriate dialect translation registration at runtime. Link dependency drift can occur when translation implementations gain new dependencies. The partial-source-intended flag signals the directory intentionally has target wrappers that are not all grouped into one library.

## Test/build signals
Build and link of both target libraries are the primary signals. Runtime tests should translate representative MLIR modules to LLVM IR and SMT-LIB, including failure-path coverage when required dialect translations are missing.
