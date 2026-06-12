# Research: sources/llvm-project/mlir/lib/Conversion/TosaToSPIRVTosa/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRTosaToSPIRVTosa` conversion library for converting TOSA IR into SPIR-V Graph/TOSA representation.

## Important APIs/data structures
The build rule uses `add_mlir_conversion_library` with `TosaToSPIRVTosa.cpp` and `TosaToSPIRVTosaPass.cpp`, and depends on `MLIRConversionPassIncGen`.

## Control Flow
CMake creates a single conversion target with public dependencies on Func, SPIR-V, SPIR-V conversion support, TOSA, transform utilities, and core MLIR libraries.

## Dependencies
Linked libraries include `MLIRFuncDialect`, `MLIRIR`, `MLIRPass`, `MLIRSPIRVDialect`, `MLIRSPIRVConversion`, `MLIRSupport`, `MLIRTransformUtils`, and `MLIRTosaDialect`.

## Integration Points
Consumers link this target to get the `createTosaToSPIRVTosa` pass and conversion patterns that create `spirv.module` and `spirv.ARM.Graph` operations.

## Risks
This conversion depends on relatively specialized SPIR-V ARM graph/tensor extensions. Build or test configurations without those dialect features would fail at compile or link time.

## Test/build signals
The main build signal is successful creation of `MLIRTosaToSPIRVTosa`. Tests should verify pass registration and conversion of functions/returns into SPIR-V Graph/TOSA constructs with target environment attributes.
