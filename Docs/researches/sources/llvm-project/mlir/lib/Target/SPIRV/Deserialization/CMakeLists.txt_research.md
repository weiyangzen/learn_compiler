# Research: sources/llvm-project/mlir/lib/Target/SPIRV/Deserialization/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRSPIRVDeserialization` translation library for importing SPIR-V binary modules into MLIR SPIR-V dialect operations.

## Important APIs/data structures
- `add_mlir_translation_library(MLIRSPIRVDeserialization ...)` declares the library.
- Sources are `DeserializeOps.cpp`, `Deserializer.cpp`, and `Deserialization.cpp`.
- `MLIRSPIRVSerializationGen` is a generated dependency, providing generated serialization/deserialization dispatch tables included by the implementation.
- Public link libraries are `MLIRIR`, `MLIRSPIRVDialect`, `MLIRSPIRVBinaryUtils`, `MLIRSupport`, and `MLIRTranslateLib`.

## Control Flow
CMake compiles the hand-written deserializer entry point, core deserializer, and op-processing code into a translation library. Generated SPIR-V serialization metadata must be produced before compilation because `DeserializeOps.cpp` includes generated deserialization functions.

## Dependencies
The target depends on the SPIR-V dialect, SPIR-V binary utilities, MLIR IR/support, translation infrastructure, and generated SPIR-V serialization/deserialization tables.

## Integration Points
The top-level SPIR-V target CMake links this library into translation registration. `Deserialization.cpp` exposes the public `spirv::deserialize` API, while `DeserializeOps.cpp` and `Deserializer.cpp` implement instruction decoding.

## Risks
If generated serialization files are stale or unavailable, operation dispatch specializations will fail to compile. Missing `MLIRSPIRVBinaryUtils` breaks string/binary helper functions. New deserializer code that uses additional dialects or libraries requires this link list to be updated.

## Test/build signals
Build success requires generated `SPIRVSerialization.inc` availability and resolution of SPIR-V dialect op/type symbols. Runtime tests should import representative SPIR-V binaries through the translation registration target and verify emitted `spirv.module` contents.
