# Research: sources/llvm-project/mlir/unittests/Analysis/Presburger/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRPresburgerTests` unit test target for Presburger analysis.

## Important APIs/Data Structures
It uses `add_mlir_unittest` with many Presburger test sources, including the listed `BarvinokTest.cpp`, `FractionTest.cpp`, and `GeneratingFunctionTest.cpp`. It links libraries with `mlir_target_link_libraries`.

## Control Flow
CMake creates `MLIRPresburgerTests` from all listed test files and helper headers, then links `MLIRPresburger`, `MLIRAffineAnalysis`, and `MLIRParser` privately.

## Dependencies
The target depends on the Presburger analysis library, affine analysis, parser support, and MLIR unittest infrastructure.

## Integration Points
This file aggregates a broad Presburger test suite. The listed subset contributes Barvinok, fraction arithmetic, and generating-function coverage to the same executable as other Presburger tests.

## Risks
Adding/removing test files requires keeping this list synchronized. Parser or affine-analysis dependencies are shared across tests, so build failures may come from files beyond the subset even when this CMake file is unchanged.

## Test/Build Signals
Successful build and passing execution of `MLIRPresburgerTests` are the direct signals. Link success verifies the needed analysis and parser libraries are available.
