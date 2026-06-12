# Research: sources/llvm-project/mlir/unittests/Conversion/PDLToPDLInterp/CMakeLists.txt

## Purpose
This CMake file defines the PDL-to-PDLInterp conversion unit test target. It compiles `RootOrderingTest.cpp` into `MLIRPDLToPDLInterpTests` and links the dialect and conversion libraries needed by the test.

## Important APIs/Data Structures
The important CMake APIs are `add_mlir_unittest` and `mlir_target_link_libraries`. The target links `MLIRArithDialect` and `MLIRPDLToPDLInterp` privately.

## Control Flow
CMake evaluates this file after `unittests/Conversion/CMakeLists.txt` adds the subdirectory. It creates the test target first, then attaches private MLIR link dependencies.

## Dependencies
The file depends on the parent-defined `add_mlir_unittest` wrapper and MLIR's CMake link helper. The source test depends on the arithmetic dialect and the PDL-to-PDLInterp conversion implementation, reflected by the private link list.

## Integration Points
This is the build integration point for root-ordering tests in the PDL-to-PDLInterp conversion pipeline. It ensures the conversion library internals used by the test are available at link time.

## Risks
If `RootOrderingTest.cpp` starts using additional dialects or IR support libraries, this target may need new private dependencies. Missing `MLIRPDLToPDLInterp` linkage would directly break access to the root ordering implementation.

## Test/Build Signals
Successful build of `MLIRPDLToPDLInterpTests` and passing `RootOrderingTest.*` cases confirm this CMake wiring is correct.
