# Research: sources/llvm-project/mlir/test/lib/Pass/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRTestPass` library containing pass-manager, dynamic pipeline, remark, and SPIR-V runner/conversion test support.

## Important APIs/Data Structures
- It reads global `MLIR_CONVERSION_LIBS` into `conversion_libs`.
- `add_mlir_library(MLIRTestPass ...)` builds the test-only pass target.
- `EXCLUDE_FROM_LIBMLIR` keeps test passes out of production `libMLIR`.
- It adds pass include directories and local test dialect include paths.

## Control Flow
CMake declares the source files, links `MLIRTestDialect`, then adds conversion libraries plus IR, SPIR-V transforms, and pass infrastructure.

## Dependencies
The target depends on `${conversion_libs}`, `MLIRIR`, `MLIRSPIRVTransforms`, `MLIRPass`, generated test dialect headers, and source test dialect headers.

## Integration Points
The library is linked into MLIR test binaries so registered pass-manager and SPIR-V pipeline test passes are available to lit.

## Risks
The broad conversion library dependency hides which conversion dialects individual files need. Missing include directories would break files that include generated test dialect headers.

## Test/Build Signals
Signals include successful `MLIRTestPass` build and lit tests finding `test-convert-to-spirv`, dynamic pipeline, pass-manager, remark, and runner pipeline registrations.
