# Research: sources/llvm-project/mlir/lib/Conversion/MemRefToEmitC/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRMemRefToEmitC` library for converting MemRef dialect operations and types to EmitC.

## Important APIs/data structures
The target uses `add_mlir_conversion_library` with `MemRefToEmitC.cpp` and `MemRefToEmitCPass.cpp`. It exports the MemRefToEmitC include directory and depends on generated conversion pass definitions.

## Control flow
CMake builds the pattern/type-conversion implementation together with the pass wrapper, links LLVM `Core`, and publishes required dialect and transform dependencies.

## Dependencies
The public dependencies are `MLIREmitCDialect`, `MLIRMemRefDialect`, and `MLIRTransforms`. These cover the target EmitC ops/types, source MemRef ops, and dialect conversion infrastructure.

## Integration points
Consumers link this target for the MemRef-to-EmitC pass or for the convert-to-EmitC dialect interface registered by the implementation.

## Risks
The implementation also uses pass infrastructure and core IR APIs through transitive dependencies; if transitive exposure changes, this CMake file may need explicit additions. Runtime C/C++ headers for malloc/aligned_alloc/memcpy are handled by the pass output, not CMake.

## Test/build signals
Build success confirms both pattern and pass sources compile with generated pass declarations. Conversion tests should verify emitted EmitC includes and generated operations for alloc, copy, globals, loads, and stores.
