# Research: sources/llvm-project/mlir/lib/Target/SPIRV/CMakeLists.txt

## Purpose
This CMake file organizes SPIR-V target support libraries for binary utilities, translation registration, and target attribute handling, while delegating serialization and deserialization to subdirectories.

## Important APIs/data structures
- `add_subdirectory(Deserialization)` and `add_subdirectory(Serialization)` include the binary import/export implementations.
- `LLVM_OPTIONAL_SOURCES` lists `SPIRVBinaryUtils.cpp`, `TranslateRegistration.cpp`, and `Target.cpp` for optional-source bookkeeping.
- `MLIRSPIRVBinaryUtils` builds `SPIRVBinaryUtils.cpp` with `MLIRIR` and `MLIRSupport`.
- `MLIRSPIRVTranslateRegistration` builds `TranslateRegistration.cpp` and links SPIR-V serialization/deserialization libraries plus IR/support.
- `MLIRSPIRVTarget` builds `Target.cpp` and links IR, GPU dialect, SPIR-V serialization, and support.

## Control Flow
Configuration first descends into deserialization and serialization directories. It then declares three libraries: utility helpers, translation registration, and SPIR-V target support. The translation-registration target links both directions of binary translation so front-end tools can register import/export commands.

## Dependencies
Dependencies include MLIR IR/support, SPIR-V serialization/deserialization libraries, GPU dialect for target support, and support libraries needed by binary utilities.

## Integration Points
This file is the top-level build aggregation point for MLIR SPIR-V target code. Tools link `MLIRSPIRVTranslateRegistration` to expose SPIR-V binary translation, `MLIRSPIRVBinaryUtils` for shared binary helpers, and `MLIRSPIRVTarget` for target-specific SPIR-V integration.

## Risks
Serialization/deserialization subdirectories must be included before targets that link them. If `TranslateRegistration.cpp` gains new dialect dependencies, this CMake file may need updates. The target library's dependency on GPU dialect indicates target logic may fail to link if GPU support is not included.

## Test/build signals
A clean build should create the three libraries and the subdirectory libraries. Link errors mentioning `MLIRSPIRVSerialization`, `MLIRSPIRVDeserialization`, GPU dialect, or binary utility symbols indicate dependency drift.
