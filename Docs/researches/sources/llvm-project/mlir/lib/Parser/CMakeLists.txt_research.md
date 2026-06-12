# Research: sources/llvm-project/mlir/lib/Parser/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRParser` library target that packages the unified MLIR parser entry points.

## Important APIs/data structures
The important build API is `add_mlir_library(MLIRParser ...)`. The target contains `Parser.cpp`, exposes `${MLIR_MAIN_INCLUDE_DIR}/mlir/Parser` as an additional header directory, and links publicly against `MLIRAsmParser`, `MLIRBytecodeReader`, and `MLIRIR`.

## Control Flow
CMake creates a single MLIR library target from `Parser.cpp`, registers parser headers for IDE/install metadata, and publishes link dependencies so downstream targets that link `MLIRParser` also receive the required parser, bytecode, and IR libraries.

## Dependencies
This target depends directly on the assembly parser for textual MLIR, bytecode reader for bytecode input, and core IR support for parsed operations, blocks, locations, and contexts.

## Integration Points
Clients that need `mlir/Parser/Parser.h` and unified parsing functions should link `MLIRParser`. The dependency is also used by the query matcher library, which links `MLIRParser` through its CMake target.

## Risks
Removing a public link dependency can surface as downstream unresolved symbols because `Parser.cpp` delegates to both assembly and bytecode readers. Adding parser sources without listing them here would leave APIs unbuilt.

## Test/build signals
Build failures in `MLIRParser` or downstream parser users signal dependency or source list problems. Parser tests that read textual and bytecode MLIR indirectly validate this CMake wiring.
