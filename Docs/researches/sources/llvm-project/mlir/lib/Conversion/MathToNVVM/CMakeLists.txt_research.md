# Research: sources/llvm-project/mlir/lib/Conversion/MathToNVVM/CMakeLists.txt

## Purpose
This CMake file builds the `MLIRMathToNVVM` library, which converts math operations to CUDA libdevice-style calls and NVVM-compatible LLVM dialect IR.

## Important APIs/data structures
The target is created with `add_mlir_conversion_library`, compiling `MathToNVVM.cpp` and exporting the MathToNVVM include directory. It depends on generated conversion pass definitions.

## Control flow
CMake links LLVM `Core` and the MLIR libraries required for source math/arithmetic ops, GPU common function-call lowerings, LLVM type conversion, NVVM dialect legality, and vector handling.

## Dependencies
Public dependencies include Arith, DialectUtils, Func, GPU runtime transform utilities, Math, LLVM common conversion, LLVM dialect, NVVM dialect, Pass, TransformUtils, Vector dialect, and VectorUtils.

## Integration points
The library integrates with GPU lowering pipelines that eventually target NVVM/PTX and need libdevice function calls instead of generic LLVM math intrinsics.

## Risks
The build target depends on GPUCommon helper headers and libraries; mismatches between helper APIs and this conversion source can break compilation. The target does not link CUDA libdevice itself, so final device linking remains a downstream responsibility.

## Test/build signals
Build signals include successful resolution of GPUCommon lowering helpers and NVVM dialect symbols. Conversion tests should verify generated `__nv_*` declarations/calls and legality of NVVM/LLVM dialect output.
