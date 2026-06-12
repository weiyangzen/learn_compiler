# Research: sources/llvm-project/mlir/lib/Conversion/MathToSPIRV/CMakeLists.txt

## Purpose
This file builds the `MLIRMathToSPIRV` conversion library that provides Math-to-SPIR-V patterns and a pass wrapper.

## Important APIs/data structures
`add_mlir_conversion_library` compiles `MathToSPIRV.cpp` and `MathToSPIRVPass.cpp`. It exports SPIR-V and IR include directories and depends on `MLIRConversionPassIncGen`.

## Control flow
CMake defines the conversion target and links the IR, Math, Pass, SPIR-V dialect, SPIR-V conversion, Support, and TransformUtils libraries.

## Dependencies
The target depends on `MLIRSPIRVDialect` and `MLIRSPIRVConversion` for target environment, type conversion, and SPIR-V ops. `MLIRMathDialect` supplies source ops, and `MLIRIR`/`MLIRSupport` cover core IR utilities used by the pattern implementation.

## Integration points
This target is used by SPIR-V lowering pipelines that need Math dialect patterns and by tools exposing the generated Math-to-SPIR-V pass.

## Risks
The additional header directory points to SPIR-V and IR include roots rather than the conversion include root, so consumers should rely on the normal project include paths for `mlir/Conversion/MathToSPIRV` headers. Pattern correctness is tightly coupled to target environment capabilities supplied by SPIR-V conversion.

## Test/build signals
Build success verifies pass generation, SPIR-V dialect, and SPIR-V conversion linkage. Tests should run the pass under different target environments to exercise GLSL and OpenCL pattern availability.
