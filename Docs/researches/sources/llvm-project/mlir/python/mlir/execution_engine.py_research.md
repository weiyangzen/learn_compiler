# Research: sources/llvm-project/mlir/python/mlir/execution_engine.py

## Purpose
This file wraps the native MLIR Python execution engine binding with convenience methods for C-interface function lookup, invocation, and runtime callback registration.

## Important APIs/Data Structures
`ExecutionEngine` subclasses `_execution_engine.ExecutionEngine`. `lookup(name)` returns a `ctypes.CFUNCTYPE(None, ctypes.c_void_p)` callable for `_mlir_ciface_<name>`. `invoke(name, *ctypes_args)` packs pointer arguments into a `void **` array and calls the function. `register_runtime(name, ctypes_callback)` registers a C callback under the same `_mlir_ciface_` naming convention.

## Control Flow
Lookup calls `raw_lookup` with the prefixed symbol name and raises `RuntimeError` on null. Invocation uses lookup, allocates a `ctypes.c_void_p` array sized to the argument count, casts each argument to `void *`, and calls the packed function. Runtime registration casts the callback to `void *` and forwards it to `raw_register_runtime`.

## Dependencies
The module depends on `_mlirExecutionEngine` from `mlir._mlir_libs` and Python `ctypes`.

## Integration Points
It connects compiled MLIR modules lowered with `llvm.emit_c_interface` to Python callers. It also integrates with runtime shims such as memref descriptor conversion helpers under `mlir.runtime`.

## Risks
All invoked arguments must be pointers matching the JITed C interface ABI; incorrect ctypes objects can corrupt execution. Registered callbacks must outlive the engine, as documented. The wrapper assumes the `_mlir_ciface_` prefix convention.

## Test/Build Signals
No inline tests are present. Signals include Python execution engine tests and the C API execution engine tests that exercise the same JIT symbol conventions.
