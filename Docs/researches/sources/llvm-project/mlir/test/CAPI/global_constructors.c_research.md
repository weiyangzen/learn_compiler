# Research: sources/llvm-project/mlir/test/CAPI/global_constructors.c

## Purpose
This C API test verifies that the MLIR execution engine can run LLVM global constructors after the user registers required callback symbols and explicitly initializes the engine.

## Important APIs/Data Structures
Important APIs include dialect registration helpers, conversion passes, `mlirExecutionEngineCreate`, `mlirExecutionEngineRegisterSymbol`, `mlirExecutionEngineInitialize`, and engine/module/context destruction. The local `initCnt` counter records callback execution.

## Control Flow
The test builds a module with `llvm.mlir.global_ctors` calling `@ctor`, which calls a private C-interface `@init_callback`. It lowers the module to LLVM, registers LLVM translations, creates the execution engine, registers `_mlir_ciface_init_callback` to point at the C `initCallback`, explicitly initializes the engine, prints the callback count, and destroys resources.

## Dependencies
The file includes MLIR C conversion, execution engine, IR, and register-everything headers plus standard C headers.

## Integration Points
The executable is conditionally defined in `test/CAPI/CMakeLists.txt` under `MLIR_ENABLE_EXECUTION_ENGINE`. It validates symbol registration behavior used by native-code runtime integration.

## Risks
The test depends on host JIT support and is marked unsupported on aarch64/arm64 targets and XFAIL on AIX. It relies on registering the callback before initialization; reordering would invalidate the test.

## Test/Build Signals
The lit header has `RUN: mlir-capi-global-constructors-test 2>&1 | FileCheck %s`, `REQUIRES: host-supports-jit`, and target restrictions. The FileCheck signal is `Init count: 1`.
