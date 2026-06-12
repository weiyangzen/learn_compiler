# Research: sources/llvm-project/mlir/lib/Conversion/ComplexToSPIRV/CMakeLists.txt

## Purpose
Defines the `MLIRComplexToSPIRV` conversion library for Complex dialect to SPIR-V dialect patterns and pass.

## Important APIs/data structures
Uses `add_mlir_conversion_library` with `ComplexToSPIRV.cpp` and `ComplexToSPIRVPass.cpp`. It exposes SPIR-V and IR include directories and depends on generated conversion pass definitions.

## Control Flow
CMake compiles pattern and pass sources into one library and links the SPIR-V conversion stack plus Complex dialect support.

## Dependencies
Links Complex dialect, IR, Pass, SPIRVDialect, SPIRVConversion, Support, and TransformUtils.

## Integration Points
Used by SPIR-V pipelines that need to represent complex values as SPIR-V composites before lowering or serialization.

## Risks
SPIR-V target legality and type conversion are provided by linked SPIR-V conversion libraries; missing those breaks both pattern compilation and pass execution.

## Test/build signals
Build success and pass tests should verify complex constants, create, real extract, and imaginary extract conversion under SPIR-V target environments.
