# Research: sources/llvm-project/mlir/unittests/TableGen/passes.td

## Purpose
`passes.td` defines fixture pass declarations used to test MLIR TableGen pass generation.

## Important APIs and Data Structures
`Pass`, pass argument/summary fields, option declarations, dependent dialect lists, and constructor metadata for `TestPass`, `TestPassWithOptions`, and `TestPassWithCustomConstructor`.

## Control Flow
The TableGen pass backend reads these definitions and emits generated C++ base classes, option storage, constructors, clone helpers, and factory declarations included by `PassGenTest.cpp`.

## Dependencies
Depends on MLIR pass TableGen classes and the CMake `mlir_tablegen` invocations in this directory.

## Integration Points
This fixture exercises the same pass-definition pipeline used by production MLIR passes.

## Risks
Definition changes can break generated constructor signatures or option cloning expectations. Custom-constructor metadata must stay aligned with the C++ test implementation.

## Test and Build Signals
Successful generation of `PassGenTest.h.inc` and passing `PassGenTest.*` indicate the definitions and generated code agree.
