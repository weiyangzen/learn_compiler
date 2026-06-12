# Research: sources/llvm-project/mlir/test/python/dialects/complex_dialect.py

## Purpose
This Python test verifies basic complex dialect operation construction through Python bindings.

## Important APIs/Data Structures
It imports `ComplexType`, `F32Type`, `func.FuncOp.from_py_func`, and `mlir.dialects.complex` as `mlir_complex`. The covered operation is `complex.AddOp`.

## Control Flow
The test creates a module and defines a Python-backed MLIR function that takes `complex<f32>`, emits `complex.add` of the argument with itself, and returns the result. FileCheck validates the printed function and operation.

## Dependencies
It depends on MLIR core Python bindings, func dialect bindings, complex dialect bindings, and FileCheck.

## Integration Points
This is a smoke test for complex dialect Python builders and their interaction with `FuncOp.from_py_func` return conversion.

## Risks
Coverage is intentionally narrow and only checks add on `complex<f32>`. Other complex operations and element types are not covered here.

## Test/Build Signals
The run line is `%PYTHON %s | FileCheck %s`. Passing means a complex add op can be built and printed from Python.
