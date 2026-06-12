# Research: sources/llvm-project/mlir/lib/Bindings/Python/LinalgPasses.cpp

## Purpose
This file defines the `_mlirLinalgPasses` Python native extension whose only runtime job is to register all MLIR Linalg dialect passes when the module is imported.

## Important APIs/data structures
The sole public binding surface is `NB_MODULE(_mlirLinalgPasses, m)`. It sets a module docstring and calls `mlirRegisterLinalgPasses()` from `mlir-c/Dialect/Linalg.h`; it does not define Python classes, functions, or data structures.

## Control Flow
Nanobind runs the module initializer at import time. The initializer assigns `m.doc()` and immediately invokes `mlirRegisterLinalgPasses`, making the pass pipeline parser aware of Linalg pass registrations for the process.

## Dependencies
The file depends on `mlir-c/Dialect/Linalg.h` for the registration function and `mlir/Bindings/Python/Nanobind.h` for `NB_MODULE`.

## Integration Points
The module is a side-effect extension used alongside `mlir.passmanager`. After import, pass pipelines parsed through the Python pass manager can reference Linalg passes registered by the C API.

## Risks
Because registration is performed as an import side effect, missing imports can make otherwise valid textual pipelines fail to parse. The module assumes `mlirRegisterLinalgPasses` is idempotent or safe to call during repeated imports/reinitialization.

## Test/build signals
Build signals are successful compilation and linking of `_mlirLinalgPasses` against the Linalg C API. Runtime tests should import the module and parse or run a representative Linalg pass pipeline through `PassManager.parse` or `PassManager.add`.
