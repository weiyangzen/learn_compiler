# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Analysis/CMakeLists.txt

## Purpose
This CMake file defines the `MLIROpenACCAnalysis` library for OpenACC analysis support code.

## Important APIs/data structures
- `add_mlir_dialect_library(MLIROpenACCAnalysis ...)` creates the build target.
- `OpenACCSupport.cpp` is the only source file in the target.
- Public link libraries expose dependencies required by the support-analysis API.

## Control Flow
CMake adds the OpenACC analysis implementation, attaches the OpenACC include directory, and publishes link dependencies. There is no runtime control flow.

## Dependencies
The target links `MLIRGPUDialect`, `MLIRIR`, `MLIROpenACCDialect`, `MLIROpenACCUtils`, and `MLIRSupport`.

## Integration Points
OpenACC passes or analyses can link `MLIROpenACCAnalysis` to obtain the `OpenACCSupport` delegation wrapper implemented in `OpenACCSupport.cpp`. The dependency on `MLIROpenACCUtils` provides the default utility implementations used when no custom support implementation is installed.

## Risks
Because the library publicly exposes GPU, OpenACC dialect, and support dependencies, missing or incorrect link visibility would break downstream analysis users. Adding more analysis sources requires updating this file.

## Test/build signals
Successful build and link of `MLIROpenACCAnalysis` is the main signal. Downstream failures involving `OpenACCSupport` or default OpenACC utility symbols would indicate dependency drift here.
