# Research: sources/llvm-project/mlir/lib/CAPI/Dialect/Bufferization.cpp

## Purpose
This file is the C API registration shim for the `Bufferization` dialect. It maps the public C dialect name `bufferization` to the C++ dialect class `mlir::bufferization::BufferizationDialect` through `MLIR_DEFINE_CAPI_DIALECT_REGISTRATION`.

## Important APIs/data structures
The only substantive API is the generated dialect registration/load pair emitted by `MLIR_DEFINE_CAPI_DIALECT_REGISTRATION(Bufferization, bufferization, mlir::bufferization::BufferizationDialect)`. It works with opaque C API context/dialect registry handles provided by `mlir/CAPI/Registration.h` and the corresponding `mlir-c/Dialect/Bufferization.h` header.

## Control Flow
There is no handwritten runtime algorithm. The registration macro expands to C-callable hooks that insert/load the dialect in an MLIR context or dialect registry. The source includes the public C header first, then registration support, then the C++ dialect definition.

## Dependencies
Dependencies are limited to the public `mlir-c` dialect header, `mlir/CAPI/Registration.h`, and the C++ dialect header named in the registration macro. The dialect CMake library links this file with `MLIRCAPIIR` and the concrete dialect library.

## Integration Points
This shim is consumed by the per-dialect C API library in `lib/CAPI/Dialect/CMakeLists.txt`. Non-C++ clients use it to register or load the dialect before parsing/building IR that references this dialect.

## Risks
The key risk is macro argument drift: the C API spelling, C++ namespace/class, and public header must agree. Because there are no additional wrappers, missing dialect features in C are not bugs in this file but absence of C API surface.

## Test/build signals
Build should compile this source and link the per-dialect C API target. C API smoke tests should call the generated registration/load function and parse or create a minimal operation/type using the dialect if the public API exposes one.

