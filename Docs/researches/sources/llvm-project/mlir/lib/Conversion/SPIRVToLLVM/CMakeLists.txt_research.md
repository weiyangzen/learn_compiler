# Research: sources/llvm-project/mlir/lib/Conversion/SPIRVToLLVM/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRSPIRVToLLVM` conversion library, covering SPIR-V-to-LLVM patterns, the pass driver, and host-side GPU launch lowering.

## Important APIs/data structures
The library sources are `ConvertLaunchFuncToLLVMCalls.cpp`, `SPIRVToLLVM.cpp`, and `SPIRVToLLVMPass.cpp`. It depends on generated pass declarations and `intrinsics_gen`.

## Control Flow
CMake registers the conversion library, adds the public conversion header directory, attaches generated dependencies, and links all dialect/conversion libraries required by the three source files.

## Dependencies
Linked dependencies include ArithToLLVM, FuncToLLVM, GPU dialect, IR, LLVM common conversion, LLVM dialect, MemRefToLLVM, SPIR-V attribute-to-LLVM conversion, SPIR-V dialect, SPIR-V utils, and Transforms.

## Integration Points
The target provides the SPIR-V-to-LLVM pass, pattern population APIs, and host-code lowering pass to MLIR tools and downstream conversion pipelines.

## Risks
This library spans both device IR conversion and host launch emulation, so missing GPU, MemRef, SPIR-V utility, or LLVM common conversion links can surface as unresolved symbols. Generated LLVM intrinsics are required by some LLVM dialect operations.

## Test/build signals
Successful build validates all three conversion sources compile together. Integration tests should link the pass into an MLIR tool and run SPIR-V module/function/global conversion plus `gpu.launch_func` host lowering.
