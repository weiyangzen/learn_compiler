# Research: sources/llvm-project/mlir/lib/Conversion/IndexToSPIRV/CMakeLists.txt

## Purpose
This CMake file builds the Index dialect to SPIR-V dialect conversion library.

## Important APIs/data structures
It defines `MLIRIndexToSPIRV` from `IndexToSPIRV.cpp`, adds the public conversion include directory, and depends on generated conversion pass declarations.

## Control Flow
The build rule compiles the Index-to-SPIRV conversion implementation and links it with SPIR-V conversion and dialect support.

## Dependencies
Link dependencies are `MLIRIndexDialect`, `MLIRSPIRVConversion`, and `MLIRSPIRVDialect`, plus LLVM `Core`.

## Integration Points
The library supplies the `convert-index-to-spirv` pass and pattern population function used by SPIR-V conversion pipelines.

## Risks
The implementation depends on SPIR-V target environment options, especially index bitwidth. Missing SPIR-V conversion linkage would break type converter and target usage.

## Test/build signals
Build success confirms conversion library integration. Runtime tests should apply the Index-to-SPIRV pass under different target environments and index bitwidth options.
