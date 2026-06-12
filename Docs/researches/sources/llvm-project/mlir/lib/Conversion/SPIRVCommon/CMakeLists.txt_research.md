# Research: sources/llvm-project/mlir/lib/Conversion/SPIRVCommon/CMakeLists.txt

## Purpose
This CMake file defines `MLIRSPIRVAttrToLLVMConversion`, the small common conversion library for SPIR-V attribute-to-LLVM support.

## Important APIs/data structures
The target is declared with `add_mlir_conversion_library` and contains `AttrToLLVMConverter.cpp`. It depends on `MLIRSPIRVEnumsIncGen`, which provides generated enum definitions used by storage-class and client-API conversion code.

## Control Flow
CMake creates the library and ensures generated SPIR-V enum headers exist before compilation. There is no runtime behavior in this file.

## Dependencies
The only explicit build dependency is SPIR-V enum generation. Header-level includes provide the public converter declaration.

## Integration Points
`MLIRSPIRVToLLVM` links this library so pointer type conversion can map SPIR-V storage classes to LLVM address spaces.

## Risks
Because this target only declares a generated-header dependency and no public link dependencies, consumers must include and link their own SPIR-V/LLVM dialect libraries as needed. Missing enum generation breaks compilation.

## Test/build signals
The main signal is successful compilation of `AttrToLLVMConverter.cpp` and successful linking from `MLIRSPIRVToLLVM`.
