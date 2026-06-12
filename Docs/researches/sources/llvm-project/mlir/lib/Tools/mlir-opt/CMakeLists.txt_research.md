# Research: sources/llvm-project/mlir/lib/Tools/mlir-opt/CMakeLists.txt

## Purpose
This CMake file defines `MLIROptLib`, the reusable implementation library behind `mlir-opt` style tools.

## Important APIs/data structures
The target is declared with `add_mlir_library(MLIROptLib MlirOptMain.cpp ...)`. It publishes headers under `${MLIR_MAIN_INCLUDE_DIR}/mlir/Tools/mlir-opt`.

## Control Flow
CMake compiles `MlirOptMain.cpp` into a library and declares all public dependencies needed for command-line parsing, MLIR parsing, pass management, bytecode output, plugins, IRDL loading, debug options, observers, and remark streaming.

## Dependencies
Public dependencies include `MLIRBytecodeWriter`, `MLIRDebug`, `MLIRObservers`, `MLIRPass`, `MLIRParser`, `MLIRPluginsLib`, `MLIRSupport`, `MLIRIRDL`, and `MLIRRemarkStreamer`.

## Integration Points
Executables that implement `mlir-opt`-like behavior link `MLIROptLib` and call `MlirOptMain` or helper CLI registration functions. The dependency on `MLIRPluginsLib` enables pass and dialect plugin loading flags.

## Risks
`MlirOptMain.cpp` touches many subsystems, so missing dependencies usually appear as link failures. Adding new command-line behavior or parse/print features often requires updating this file to keep CMake consistent.

## Test/build signals
Primary signal is successful `MLIROptLib` and `mlir-opt` linking. Functional tests for pass pipelines, bytecode emission, IRDL loading, plugins, remarks, diagnostics verification, and split input validate the declared dependencies.
