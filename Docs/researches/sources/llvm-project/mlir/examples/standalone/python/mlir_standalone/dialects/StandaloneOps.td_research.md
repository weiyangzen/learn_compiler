# Research: sources/llvm-project/mlir/examples/standalone/python/mlir_standalone/dialects/StandaloneOps.td

## Purpose
Wrapper TableGen file used to generate Python bindings for standalone operations.

## Important APIs/Data Structures
Includes `Standalone/StandaloneOps.td` under a Python-binding-specific include guard.

## Control Flow
CMake points the Python binding generator at this file; tablegen follows the include to the canonical op definitions and emits `_standalone_ops_gen.py`.

## Dependencies
Depends on the standalone ODS operation definitions and MLIR Python op binding tablegen backend.

## Integration Points
Referenced by `declare_mlir_dialect_python_bindings` in the Python CMake file.

## Risks
It is a pass-through wrapper, so include path correctness is the main concern. Divergence from canonical ops would break binding consistency.

## Test/Build Signals
Generated Python op binding file and successful Python import of `standalone.foo` support.
