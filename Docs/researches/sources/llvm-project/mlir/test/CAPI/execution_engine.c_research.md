# Research: sources/llvm-project/mlir/test/CAPI/execution_engine.c

## Purpose
This C test validates MLIR C API execution engine creation and invocation. It checks both simple JIT execution of a lowered function and creation of an engine for a module that still contains OpenMP operations after partial lowering.

## Important APIs/Data Structures
Key APIs include `MlirContext`, `MlirModule`, `MlirPassManager`, conversion pass constructors, `mlirRegisterAllLLVMTranslations`, `MlirExecutionEngine`, `mlirExecutionEngineCreate`, `mlirExecutionEngineInvokePacked`, and `mlirExecutionEngineDestroy`.

## Control Flow
`registerAllUpstreamDialects` creates a dialect registry, registers all dialects, appends it to the context, and destroys the registry. `lowerModuleToLLVM` builds a pass manager that converts funcs and nested arith ops to LLVM. `testSimpleExecution` parses an `add` function with `llvm.emit_c_interface`, lowers it, creates the JIT, invokes `add` with packed input/result pointers, prints `84`, and cleans up. `testOmpCreation` parses an OpenMP-containing module, lowers non-OpenMP pieces, and verifies engine creation succeeds without running it.

## Dependencies
The test includes MLIR C headers for conversion, execution engine, IR, and register-everything, plus standard C headers.

## Integration Points
The executable is declared in `test/CAPI/CMakeLists.txt` when `MLIR_ENABLE_EXECUTION_ENGINE` is enabled. The RUN line pipes output through FileCheck and requires `host-supports-jit`.

## Risks
The test is target-sensitive: it is XFAILed on AIX and contains s390 signature handling. It assumes JIT support and that LLVM/OpenMP translations are registered by the C API path.

## Test/Build Signals
Inline signals are `RUN: mlir-capi-execution-engine-test 2>&1 | FileCheck %s`, `REQUIRES: host-supports-jit`, `XFAIL: system-aix`, and checks for `Input: 42 Result: 84` and OpenMP engine creation success.
