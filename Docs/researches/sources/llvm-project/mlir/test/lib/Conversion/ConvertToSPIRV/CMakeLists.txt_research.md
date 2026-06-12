# Research: sources/llvm-project/mlir/test/lib/Conversion/ConvertToSPIRV/CMakeLists.txt

## Purpose

Builds the SPIR-V conversion test support library.

## Important APIs and Data Structures

Defines `MLIRTestConvertToSPIRV` from SPIR-V signature conversion and vector unrolling test sources, excluded from `libMLIR.so`.

## Control Flow

CMake compiles the two conversion test passes and links the SPIR-V, vector, transform, func, arith, and pass libraries they require.

## Dependencies

Depends on MLIR SPIR-V conversion/dialect libraries, vector transforms, transform utilities, func/arith dialects, and CMake MLIR macros.

## Integration Points

Included by the conversion test library tree so test binaries can register focused SPIR-V conversion passes.

## Risks

Link omissions cause pass registration or pattern population failures; adding new test sources requires updating this file.

## Test and Build Signals

Build signal is successful `MLIRTestConvertToSPIRV` target linkage.
