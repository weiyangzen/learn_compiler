# Research: sources/llvm-project/mlir/lib/Bindings/Python/ExecutionEngineModule.cpp

## Purpose
`ExecutionEngineModule.cpp` defines the `_mlirExecutionEngine` Python extension module. It exposes an owning Python wrapper for `MlirExecutionEngine`, including construction from a module, capsule interop, symbol lookup/registration, initialization, and object-file dumping.

## Important APIs/data structures
- `PyExecutionEngine` owns an `MlirExecutionEngine` and destroys it in the destructor unless released.
- Move construction transfers the raw engine and nulls the source.
- `referencedObjects` stores Python callbacks/ctypes objects whose raw pointers are registered with the execution engine.
- Python class `ExecutionEngine` exposes constructor, `_CAPIPtr`, `_CAPICreate`, `_testing_release`, `raw_lookup`, `raw_register_runtime`, `initialize`, and `dump_to_object_file`.

## Control Flow
The Python constructor converts shared library path strings into `MlirStringRef` values and calls `mlirExecutionEngineCreate`. A null result throws `std::runtime_error`; otherwise placement-new initializes the C++ wrapper. Runtime symbol registration stores the callback object to extend lifetime, extracts its `.value` integer pointer, and registers it as a symbol. Capsule creation and factory methods convert between Python capsules and raw C handles.

## Dependencies
- `mlir-c/ExecutionEngine.h` supplies execution engine lifecycle, lookup, registration, initialization, dump, and capsule APIs.
- `IRCore.h` supplies `PyModule`.
- Nanobind and adaptors provide Python class binding and conversion.

## Integration Points
The module is used by MLIR Python JIT workflows after lowering to LLVM-compatible dialects. It integrates with Python ctypes callbacks for runtime symbols, with shared library loading, and with the MLIR Python C API capsule convention.

## Risks
- `raw_lookup` returns an integer address; safe invocation is left to higher-level Python code.
- `raw_register_runtime` assumes callback objects expose a valid `.value` pointer and keeps them alive only through the engine wrapper.
- `_testing_release` intentionally leaks the backing engine for tests; accidental use can leak resources.
- Engine creation requires modules already lowered to LLVM-translatable IR and resolvable runtime dependencies.

## Test/build signals
Tests should create an execution engine from a lowered module, register runtime callbacks, lookup packed functions, initialize global constructors, dump object files, and validate capsule round-trip. Build failures indicate execution engine C API drift or missing JIT support.
