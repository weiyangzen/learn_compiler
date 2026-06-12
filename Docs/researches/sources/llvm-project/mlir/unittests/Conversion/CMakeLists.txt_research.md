# Research: sources/llvm-project/mlir/unittests/Conversion/CMakeLists.txt

## Purpose
This CMake file registers conversion-related MLIR unit tests. In this subset, it delegates to the `PDLToPDLInterp` subdirectory.

## Important APIs/Data Structures
The only important CMake command is `add_subdirectory(PDLToPDLInterp)`.

## Control Flow
When the top-level MLIR unittests CMake file adds `Conversion`, this file immediately adds the `PDLToPDLInterp` child directory so its tests can define their target.

## Dependencies
It depends on the `PDLToPDLInterp` subdirectory and its CMake file existing. It also depends on the parent CMake context for MLIR unittest helper definitions.

## Integration Points
This file is the build bridge from the general Conversion unittest category to the PDL-to-PDLInterp root-ordering tests.

## Risks
Because it contains only a subdirectory registration, the main risk is accidentally dropping all conversion tests in this subtree by removing or renaming the line. Additional conversion unittest areas would need to be explicitly added here.

## Test/Build Signals
Successful CMake traversal into `Conversion/PDLToPDLInterp` and creation of `MLIRPDLToPDLInterpTests` confirm this file is working.
