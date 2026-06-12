# Research: sources/llvm-project/mlir/lib/Conversion/FuncToSPIRV/CMakeLists.txt

## Purpose
This build file defines the `MLIRFuncToSPIRV` conversion library. It packages Func-to-SPIR-V pattern and pass implementation sources into one MLIR conversion target.

## Important APIs/data structures
The library is declared with `add_mlir_conversion_library`. Its compiled sources are `FuncToSPIRV.cpp` and `FuncToSPIRVPass.cpp`. It declares generated pass dependency `MLIRConversionPassIncGen`.

## Control flow
CMake configures the conversion target, adds SPIR-V and IR include directories as additional header search roots, records tablegen pass generation as a build dependency, and links required MLIR component libraries publicly.

## Dependencies
The public link dependencies are `MLIRFuncDialect`, `MLIRIR`, `MLIRPass`, `MLIRSPIRVDialect`, `MLIRSPIRVConversion`, `MLIRSupport`, and `MLIRTransformUtils`. These match the implementation's use of Func ops, SPIR-V ops/conversion utilities, pass infrastructure, and dialect conversion helpers.

## Integration points
Downstream conversion pipelines link this library when they need `populateFuncToSPIRVPatterns` and the generated `ConvertFuncToSPIRVPass`. The public linkage makes its dependencies visible to consumers that compose larger SPIR-V conversion tools.

## Risks
Omitting `MLIRSPIRVConversion` or generated pass dependencies would surface as missing symbols or include-generation ordering failures. Adding new implementation files or dependencies in this directory requires keeping this list synchronized.

## Test/build signals
A successful build of `MLIRFuncToSPIRV` verifies that pass declarations, Func dialect types, SPIR-V conversion utilities, and the pattern/pass sources compile and link together.
