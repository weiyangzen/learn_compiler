# Research: sources/llvm-project/mlir/unittests/ExecutionEngine/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRExecutionEngineTests` target for execution-engine and memref runtime utility tests.

## Important APIs/Data Structures
It sets `LLVM_LINK_COMPONENTS` to `nativecodegen`, `native`, `orcjit`, and `support`, then uses `add_mlir_unittest`, `mlir_target_link_libraries`, and `target_link_libraries`.

## Control Flow
CMake configures LLVM link components, declares the test target with `DynamicMemRef.cpp`, `StridedMemRef.cpp`, and `Invoke.cpp`, links MLIR conversion/register dialect libraries, then links `MLIRExecutionEngine`.

## Dependencies
Explicit MLIR dependencies are `MLIRArithToLLVM`, `MLIRMemRefToLLVM`, `MLIRReconcileUnrealizedCasts`, `MLIRRegisterAllDialects`, and `MLIRExecutionEngine`.

## Integration Points
This file connects JIT invocation tests and runtime memref container tests to LLVM native target and ORC JIT support.

## Risks
Execution-engine tests are sensitive to host JIT support and platform guards in source files. Missing native target components would break JIT creation or linking.

## Test/Build Signals
Successful build shows the execution engine tests can link against LLVM native JIT support, MLIR lowering passes, dialect registration, and runtime execution support.
