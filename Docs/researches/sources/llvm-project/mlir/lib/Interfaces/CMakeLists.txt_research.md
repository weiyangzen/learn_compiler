# Research: sources/llvm-project/mlir/lib/Interfaces/CMakeLists.txt

## Purpose
This CMake file defines MLIR interface libraries under `mlir/lib/Interfaces`. It maps interface implementation files to build targets, generated TableGen dependencies, and public link dependencies.

## Important APIs/data structures
The local function `add_mlir_interface_library(name)` creates `MLIR${name}` from `${name}.cpp`, adds interface headers, depends on `MLIR${name}IncGen`, and links `MLIRIR`. Specialized libraries are defined for `MLIRFunctionInterfaces`, `MLIRInferStridedMetadataInterface`, `MLIRLoopLikeInterface`, `MLIRSubsetOpInterface`, `MLIRTilingInterface`, and `MLIRValueBoundsOpInterface`.

## Control Flow
CMake first declares optional sources, then defines the helper, then emits library targets in dependency order. The file ends by adding the `Utils` subdirectory.

## Dependencies
Most targets depend on generated `IncGen` targets and `MLIRIR`. Some add explicit dependencies such as `MLIRCallInterfaces`, `MLIRControlFlowInterfaces`, `MLIRFunctionInterfaces`, `MLIRDestinationStyleOpInterface`, `MLIRValueBoundsOpInterface`, `MLIRAnalysis`, `MLIRViewLikeInterface`, and `MLIRDialectUtils`.

## Integration Points
This file is the build integration point for all listed interface `.cpp` files. Downstream dialect and transform libraries link these interface targets to query or implement shared operation contracts.

## Risks
Incorrect target dependencies can produce flaky generated-include builds or missing symbols. The `LLVM_OPTIONAL_SOURCES` list must stay aligned with optional interface sources even when not all are built in a given configuration.

## Test/build signals
Primary signal is CMake configure/generate success and successful compilation of each `MLIR*Interface` target. Link failures identify missing public dependencies.
