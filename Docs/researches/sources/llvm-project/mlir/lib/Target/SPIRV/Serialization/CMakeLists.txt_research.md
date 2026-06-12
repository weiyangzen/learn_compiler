# Research: sources/llvm-project/mlir/lib/Target/SPIRV/Serialization/CMakeLists.txt

## Purpose

This build file defines the `MLIRSPIRVSerialization` translation library. It collects the SPIR-V serialization implementation sources and declares the generated serialization dependency plus public link libraries needed by MLIR translation infrastructure.

## Important APIs/data structures

- Uses `add_mlir_translation_library(MLIRSPIRVSerialization ...)`.
- Compiles three listed implementation files: `Serialization.cpp`, `Serializer.cpp`, and `SerializeOps.cpp`.
- Declares `DEPENDS MLIRSPIRVSerializationGen`, indicating generated serialization code must be available before this target builds.
- Public link libraries are `MLIRIR`, `MLIRSPIRVDialect`, `MLIRSPIRVBinaryUtils`, `MLIRSupport`, and `MLIRTranslateLib`.

## Control Flow

At CMake configure/generate time this file registers a translation library target. During build, CMake ensures generated SPIR-V serialization artifacts exist, compiles the three implementation files, and links them against MLIR IR, SPIR-V dialect, binary utilities, support, and translation libraries.

## Dependencies

- Depends on MLIR's CMake function `add_mlir_translation_library`.
- Depends on the generated target `MLIRSPIRVSerializationGen`.
- Depends on the local binary utilities target for common SPIR-V binary helpers.
- Depends on SPIR-V dialect definitions and MLIR translation support.

## Integration Points

- This target is the build-level integration point for the serializer entry point, serializer core, and op-specific serializer methods.
- Consumers of MLIR SPIR-V binary serialization link against `MLIRSPIRVSerialization`.
- The dependency on `MLIRSPIRVSerializationGen` connects ODS-generated serialization dispatch with the handwritten serializer code.

## Risks

- Adding serializer source files without updating this list would omit them from the library.
- Removing or misordering generated dependencies could produce include/build failures for `SPIRVSerialization.inc`.
- Missing public link dependencies could show up as downstream link failures rather than local compile errors.
- The target does not include deserialization sources; build ownership is intentionally limited to serialization.

## Test/build signals

- The primary build signal is successful construction of the `MLIRSPIRVSerialization` target and any downstream translation binaries that link it.
- Generated include availability is tested indirectly through compilation of `SerializeOps.cpp`.
- I did not run a build or test command for this research pass.
