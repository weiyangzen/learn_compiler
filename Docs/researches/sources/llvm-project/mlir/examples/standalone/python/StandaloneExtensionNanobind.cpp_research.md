# Research: sources/llvm-project/mlir/examples/standalone/python/StandaloneExtensionNanobind.cpp

## Purpose
Implements the nanobind extension module that exposes standalone dialect registration, `CustomType`, and sample overloaded floating-point type functions to Python.

## Important APIs/Data Structures
`PyCustomType` derived from MLIR Python `PyConcreteType`, `PyCustomType::bindDerived`, `NB_MODULE(_standaloneDialectsNanobind, m)`, `register_dialects`, and overloads of `print_fp_type`.

## Control Flow
The module creates a `standalone` submodule, binds `CustomType.get`, registers arith and standalone dialect handles into a context, optionally loads dialects, and exposes overloads selected by MLIR Python type wrappers.

## Dependencies
Depends on standalone C API, arith C API, MLIR Python IR/type/nanobind headers, and nanobind itself.

## Integration Points
Built by the standalone Python CMake file and imported through `dialects/standalone_nanobind.py`.

## Risks
The `load` branch registers the standalone dialect twice and appears to omit `mlirDialectHandleLoadDialect` for standalone. Domain/package macros must match the package build.

## Test/Build Signals
Python smoketest imports the module, registers dialects, constructs `CustomType`, parses `standalone.foo`, and dispatches `print_fp_type` overloads.
