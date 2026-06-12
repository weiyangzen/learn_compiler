# Research: sources/llvm-project/mlir/unittests/Dialect/OpenACC/CMakeLists.txt

## Purpose
This file aggregates OpenACC dialect unit tests into `MLIROpenACCTests`.

## Important APIs/Data Structures
The source list includes codegen op tests, op builder tests, op/type interface tests, and utility tests for codegen, GPU modules, loop conversion, tiling, and general OpenACC utilities.

## Control Flow
CMake registers nine OpenACC test sources, then links core IR plus Affine, DLTI, Func, GPU, LLVM, MemRef, Arith, OpenACC, OpenACCUtils, SCF, and ControlFlow dialect libraries.

## Dependencies
The dependency set mirrors the test surface: OpenACC utilities create and inspect GPU, SCF, Func, MemRef, Arith, DLTI, LLVM, Affine, and ControlFlow IR.

## Integration Points
This is the build-system entry point for all OpenACC unit tests in this subset.

## Risks
The target is broad; removing a dependency can break only one utility cluster. New OpenACC tests must be added here to run.

## Test/Build Signals
Successful build of `MLIROpenACCTests` means all listed OpenACC test files compile and link against their dialect utility libraries.
