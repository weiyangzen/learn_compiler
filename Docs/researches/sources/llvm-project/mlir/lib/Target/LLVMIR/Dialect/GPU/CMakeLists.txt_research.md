# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/GPU/CMakeLists.txt

## Purpose
Builds the GPU-to-LLVMIR translation library.

## Important APIs/data structures
Defines `MLIRGPUToLLVMIRTranslation` from `GPUToLLVMIRTranslation.cpp` and `SelectObjectAttr.cpp`.

## Control Flow
Compiles GPU translation support and links the GPU dialect, LLVM dialect, MLIR support, and LLVMIR export library.

## Dependencies
`MLIRGPUDialect`, `MLIRLLVMDialect`, `MLIRTargetLLVMIRExport`, `MLIRIR`, `MLIRSupport`, and LLVM Core.

## Integration Points
Linked into to-LLVMIR translation registration and used by GPU offloading/target serialization paths.

## Risks
The library includes object-selection support in addition to operation translation; both need to remain linked for complete GPU export behavior.

## Test/build signals
Build target success plus tests for `gpu.binary` embedding, object selection, and `gpu.launch_func` lowering.
