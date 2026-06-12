# Research: sources/llvm-project/mlir/lib/Tools/mlir-reduce/CMakeLists.txt

## Purpose
This CMake file builds the reusable `MLIRReduceLib` library that contains the `mlir-reduce` driver routine.

## Important APIs/data structures
It declares `add_mlir_library(MLIRReduceLib MlirReduceMain.cpp ...)` and links publicly against `MLIRIR`, `MLIRParser`, `MLIRPass`, `MLIRReduce`, and `MLIRSupport`.

## Control Flow
There is no runtime control flow. CMake creates a single-source MLIR library target and records its public dependencies.

## Dependencies
The dependencies match `MlirReduceMain.cpp`: parsing input IR, running pass pipelines, reducer passes, and MLIR support utilities.

## Integration Points
Tool binaries can link this library to expose `mlirReduceMain`. Public dependencies propagate to downstream binaries that use the reduction driver.

## Risks
Missing link libraries would usually appear as unresolved parser/pass/reducer symbols. Adding new reducer driver functionality may require keeping this list synchronized.

## Test/build signals
Successful target configuration and link are the primary signals. Build failures are likely to identify dependency drift between the main source and this CMake target.
