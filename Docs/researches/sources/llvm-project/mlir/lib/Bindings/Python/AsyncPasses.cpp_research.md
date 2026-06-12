# Research: sources/llvm-project/mlir/lib/Bindings/Python/AsyncPasses.cpp

## Purpose
`AsyncPasses.cpp` defines the `_mlirAsyncPasses` Python extension module. Importing the module registers all Async dialect passes with MLIR's pass registry through the C API.

## Important APIs/data structures
- `NB_MODULE(_mlirAsyncPasses, m)` creates the nanobind module.
- `m.doc()` sets a concise module description.
- `mlirRegisterAsyncPasses()` is the only registration call and is executed during module initialization.

## Control Flow
Module import enters the `NB_MODULE` body, sets documentation, and immediately calls `mlirRegisterAsyncPasses`. There is no Python class or function surface beyond the side effect of registration.

## Dependencies
- `mlir-c/Dialect/Async.h` provides `mlirRegisterAsyncPasses`.
- `mlir/Bindings/Python/Nanobind.h` provides `NB_MODULE` and nanobind integration.

## Integration Points
The module is loaded by the MLIR Python packaging layer when Async passes need to be made available to Python pass-manager pipelines. It integrates with the global pass registry rather than returning pass objects directly.

## Risks
- Import order matters only insofar as pass registration must happen before users parse or run pipelines referencing Async passes.
- Duplicate registration behavior is delegated to the MLIR C API; this wrapper has no guard.
- Any rename of the generated extension module must be reflected in packaging/import code.

## Test/build signals
Build coverage comes from compiling the Python extension against the Async C API. Runtime tests should import `_mlirAsyncPasses` or the public Python wrapper and verify Async pass pipeline names can be parsed/registered.
