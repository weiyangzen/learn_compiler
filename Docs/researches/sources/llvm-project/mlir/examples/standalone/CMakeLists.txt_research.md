# Research: sources/llvm-project/mlir/examples/standalone/CMakeLists.txt

## Purpose
Configures the standalone out-of-tree MLIR dialect example, both as an external project using installed MLIR and as part of the LLVM external-project build.

## Important APIs/Data Structures
Defines `STANDALONE_SOURCE_DIR`, `STANDALONE_BINARY_DIR`, Python package variables, and subdirectories `include`, `lib`, `python`, `test`, `standalone-opt`, `standalone-plugin`, and `standalone-translate`.

## Control Flow
The file detects whether it is external or nested, finds or imports MLIR/LLVM CMake configuration, configures output paths and include directories, sets Python binding package names/domains, then adds all component subdirectories.

## Dependencies
Depends on `find_package(MLIR)`, LLVM CMake modules, `MLIRDetectPythonEnv`, `AddMLIR`, `TableGen`, and parent LLVM variables when built in-tree.

## Integration Points
This is the root build file for the standalone example and demonstrates the integration contract expected for downstream MLIR dialect projects.

## Risks
External and in-tree branches set different include/output paths; mismatches can break generated includes. Python setup is repeated in both the general and bindings sections and depends on MLIR Python options.

## Test/Build Signals
Signals are configured standalone libraries, tools, plugin, translation tool, tests, and optional Python package targets.
