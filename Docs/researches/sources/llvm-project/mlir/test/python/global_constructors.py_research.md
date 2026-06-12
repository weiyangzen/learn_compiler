# Research: sources/llvm-project/mlir/test/python/global_constructors.py

## Purpose

`global_constructors.py` tests that MLIR JIT execution can run LLVM global constructors that call back into a Python-registered runtime function.

## Important APIs/Data Structures

It uses `ExecutionEngine`, `register_runtime`, `PassManager.parse`, `lowerToLLVM`, ctypes callback support from `mlir.runtime`, and MLIR module text containing global constructor machinery.

## Control Flow

The test lowers a module with a global constructor, registers a Python callback, creates an execution engine, and invokes code such that the constructor callback executes before normal function flow. Logging to stderr gives FileCheck a unified stream.

## Dependencies

Dependencies are `gc`, `sys`, `os`, `tempfile`, `mlir.ir`, `mlir.passmanager`, `mlir.execution_engine`, and `mlir.runtime`.

## Integration Points

It integrates Python runtime callback registration with LLVM global constructor execution in the MLIR JIT.

## Risks

The test is unsupported on some ARM/aarch64 targets and requires host JIT support. Constructor ordering, callback lifetime, and LLVM lowering changes can affect behavior.

## Test/Build Signals

Lit marks `REQUIRES: host-supports-jit` and excludes aarch64/arm64 targets. FileCheck validates the `testJITCallbackInGlobalCtor` label and callback execution output.
