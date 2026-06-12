# Research: sources/llvm-project/mlir/lib/Conversion/ConvertToLLVM/CMakeLists.txt

## Purpose
Defines two related libraries: `MLIRConvertToLLVMInterface` for generated conversion interfaces and `MLIRConvertToLLVMPass` for the generic convert-to-LLVM pass.

## Important APIs/data structures
Uses `LLVM_OPTIONAL_SOURCES` for `ConvertToLLVMPass.cpp` and `ToLLVMInterface.cpp`. `MLIRConvertToLLVMInterface` depends on generated interface code, while `MLIRConvertToLLVMPass` depends on generated conversion pass declarations.

## Control Flow
CMake builds the interface source into a small reusable library, then builds the pass library against that interface, LLVM common conversion, LLVMDialect, rewrite, support, and transform utilities.

## Dependencies
Interface library links IR and Support. Pass library links IR, ConvertToLLVMInterface, LLVMCommonConversion, LLVMDialect, Pass, Rewrite, Support, and TransformUtils.

## Integration Points
The interface library is consumed by dialect-specific conversion libraries that register Convert-to-LLVM hooks, while the pass library provides the generic pass driver.

## Risks
Generated interface dependency must be present or included `.inc` files will fail. Separating interface and pass targets reduces cycles but requires downstream targets to link the correct one.

## Test/build signals
Build both targets and run generic Convert-to-LLVM tests covering static/dynamic modes, filter dialects, and op/attribute interface population.
