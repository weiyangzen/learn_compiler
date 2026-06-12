# Research: sources/llvm-project/mlir/test/python/ir/diagnostic_handler.py

## Purpose
This test validates Python diagnostic handler registration, lifetime, callback behavior, note propagation, exception handling, and the built-in diagnostic collection helper.

## Important APIs/Data Structures
Key APIs are `Context.attach_diagnostic_handler`, diagnostic callback objects, diagnostic notes, `Diagnostic.severity`, `Diagnostic.location`, handler `detach`, and the test extension function `test_diagnostics_with_errors_and_notes` from `_mlirPythonTestNanobind`.

## Control Flow
Lifecycle tests attach handlers, destroy contexts, use `with` blocks, and detach explicitly. Callback tests parse invalid IR or call the C++ test helper to emit diagnostics, then return true/false to mark handled state or raise exceptions to check error propagation.

## Dependencies
The file imports `gc`, `mlir.ir`, and `_mlirPythonTestNanobind.test_diagnostics_with_errors_and_notes`. It depends on MLIR diagnostic emission and Python exception conversion.

## Integration Points
It bridges MLIR's C++ diagnostic engine, the Python callback layer, and the custom test nanobind module.

## Risks
Handler lifetimes are subtle: escaping diagnostics, detached handlers, callback exceptions, and note lists can expose dangling wrappers or swallowed diagnostics.

## Test/Build Signals
The test runs under `%PYTHON %s | FileCheck %s`. FileCheck confirms callback output, note text, exception diagnostics, and built-in collection formatting.
