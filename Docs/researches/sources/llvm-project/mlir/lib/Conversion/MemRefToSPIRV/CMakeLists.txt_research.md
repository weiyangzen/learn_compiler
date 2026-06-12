# Research: sources/llvm-project/mlir/lib/Conversion/MemRefToSPIRV/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRMemRefToSPIRV` conversion library. It groups the MemRef-to-SPIR-V conversion patterns, storage-class mapping pass, and conversion pass implementation into one build target.

## Important APIs/data structures
- `add_mlir_conversion_library(MLIRMemRefToSPIRV ...)` declares the conversion library.
- Source members are `MapMemRefStorageClassPass.cpp`, `MemRefToSPIRV.cpp`, and `MemRefToSPIRVPass.cpp`.
- `ADDITIONAL_HEADER_DIRS` exposes SPIR-V and IR include roots.
- `DEPENDS MLIRConversionPassIncGen` ensures generated pass declarations are available.
- `LINK_LIBS PUBLIC` publishes dialect and utility dependencies to users of this library.

## Control Flow
During configuration, CMake creates the conversion target, associates the three source files, arranges generated pass dependencies, and links required MLIR libraries. There is no runtime control flow in this file; its behavior is build graph construction.

## Dependencies
The target links `MLIRFunctionInterfaces`, `MLIRIR`, `MLIRMemRefDialect`, `MLIRPass`, `MLIRSPIRVDialect`, `MLIRSPIRVConversion`, `MLIRSupport`, and `MLIRTransformUtils`. These match the C++ files' use of function interfaces, memref operations, SPIR-V conversion targets/type conversion, pass plumbing, and recursive type/attribute replacement.

## Integration Points
The library is the build unit consumed by tools or aggregate MLIR conversion libraries that need MemRef-to-SPIR-V lowering. Its generated-pass dependency connects it to the central conversion pass TableGen pipeline.

## Risks
Missing a linked library can appear as compile or link failures when conversion patterns reference dialect operations or type converter APIs. Because all three implementation files live in one target, accidental removal of one source can silently drop pass registration or pattern population from the library.

## Test/build signals
Useful build signals are successful CMake configuration and linking of `MLIRMemRefToSPIRV`. Functional signals come from `mlir-opt` pipelines that run storage-class mapping and MemRef-to-SPIR-V conversion, proving that the target includes both pass setup and rewrite patterns.
