# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/IR/BufferizationTypeInterfaces.cpp

## Purpose
Provides generated implementation support for Bufferization type interfaces.

## Important APIs/data structures
Includes `BufferizationTypeInterfaces.h` and generated `BufferizationTypeInterfaces.cpp.inc` inside the `mlir::bufferization` namespace. The important interfaces are `TensorLikeType` and `BufferLikeType`, which model how tensor-like values map to buffer-like values.

## Control Flow
There is no handwritten control flow. The generated include supplies the type-interface dispatch and model plumbing.

## Dependencies
Depends on TableGen-generated type interface code. Runtime external models for builtin tensor/memref types are attached in `BufferizationDialect.cpp`.

## Integration Points
The type interfaces are queried by `BufferizableOpInterface.cpp` for default buffer type conversion and compatible buffer verification. They generalize bufferization beyond only builtin tensor/memref types.

## Risks
Correctness depends on interface models providing compatible shapes, element types, memory spaces, and diagnostics. Missing external models force callers to fail or rely on builtin-only assumptions.

## Test/build signals
Build validates generated interface code. Tests should query the interfaces on builtin ranked/unranked tensor and memref types after loading `BufferizationDialect`.
