# Research: sources/llvm-project/mlir/lib/Conversion/LLVMCommon/CMakeLists.txt

## Purpose
This CMake file builds `MLIRLLVMCommonConversion`, the shared support library used by many MLIR-to-LLVM dialect conversions.

## Important APIs/data structures
The library includes conversion target setup, function discardable attribute lowering, lowering options, memref descriptor builders, conversion patterns, print-call helpers, struct builders, type conversion, and vector pattern helpers.

## Control Flow
CMake compiles all common helper `.cpp` files into a single conversion support library and links it with core MLIR IR, LLVM dialect, support, and transforms.

## Dependencies
It links LLVM `Core` and public MLIR libraries `MLIRIR`, `MLIRLLVMDialect`, `MLIRSupport`, and `MLIRTransforms`.

## Integration Points
Downstream conversion libraries such as Index-to-LLVM and GPU-to-ROCDL link this library to reuse `LLVMTypeConverter`, `ConvertToLLVMPattern`, descriptor builders, and target utilities.

## Risks
Because the library is shared infrastructure, changes can affect many dialect lowerings. Build dependencies must remain minimal but sufficient for all helper implementations.

## Test/build signals
Successful build validates common conversion support. Behavioral signals come from downstream conversion tests that exercise memref descriptors, function signatures, vectors, target legality, and runtime helper calls.
