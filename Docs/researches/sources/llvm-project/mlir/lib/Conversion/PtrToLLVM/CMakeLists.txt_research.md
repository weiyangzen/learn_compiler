# Research: sources/llvm-project/mlir/lib/Conversion/PtrToLLVM/CMakeLists.txt

## Purpose
Defines the `MLIRPtrToLLVM` conversion library target for building Ptr dialect to LLVM dialect lowering support.

## Important APIs/data structures
The CMake target uses `add_mlir_conversion_library` with source `PtrToLLVM.cpp`. It declares additional header search roots, pass-inc generation dependency, LLVM `Core` component linkage, and public MLIR library dependencies.

## Control Flow
During the MLIR build, this file registers a library target, arranges generated conversion pass headers to be available first, and links the implementation against the Ptr dialect, LLVM common conversion utilities, and LLVM dialect.

## Dependencies
Depends on `MLIRConversionPassIncGen`, `MLIRPtrDialect`, `MLIRLLVMCommonConversion`, and `MLIRLLVMDialect`. It also links LLVM `Core`.

## Integration Points
The library contains the implementation of `ptr::populatePtrToLLVMConversionPatterns` and `ptr::registerConvertPtrToLLVMInterface`, making Ptr lowering available to conversion pipelines that link this target.

## Risks
Missing `MLIRLLVMCommonConversion` would break descriptor helpers and conversion pattern bases. Header directory naming must stay aligned with installed include paths for downstream users.

## Test/build signals
Successful build of `MLIRPtrToLLVM` is the primary signal. Conversion tests using Ptr ops to LLVM should link this library and fail early if any listed dialect dependency is absent.
