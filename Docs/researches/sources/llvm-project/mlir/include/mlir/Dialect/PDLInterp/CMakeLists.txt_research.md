# Research: sources/llvm-project/mlir/include/mlir/Dialect/PDLInterp/CMakeLists.txt

## Purpose
Routes PDL interpreter dialect build configuration to its `IR` subdirectory.

## Important APIs/Data Structures
The file contains only `add_subdirectory(IR)`.

## Control Flow
CMake descends into the interpreter dialect `IR` directory during configuration.

## Dependencies
Depends on `IR/CMakeLists.txt` to define generation for `PDLInterpOps`.

## Integration Points
This parent hook makes the PDL interpreter dialect available to the larger MLIR include-generation build.

## Risks
If this subdirectory is not added, generated PDLInterp dialect and op headers are missing even though source includes may still reference them.

## Test/Build Signals
CMake configuration and generation should show the nested `PDLInterpOps` targets. Compilation of `PDLInterp.h` consumers confirms the path is active.
