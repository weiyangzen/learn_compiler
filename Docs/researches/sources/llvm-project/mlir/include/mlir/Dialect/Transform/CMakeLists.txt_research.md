# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/CMakeLists.txt

## Purpose
Lists the include-tree subdirectories that participate in building/generating the MLIR Transform dialect and its extensions.

## Important APIs/Data Structures
The file uses `add_subdirectory` for `DebugExtension`, `Interfaces`, `IR`, `IRDLExtension`, `LoopExtension`, `PDLExtension`, `SMTExtension`, `Transforms`, and `TuneExtension`.

## Control Flow
CMake descends into each subdirectory during configuration. Each child directory contributes its own TableGen targets, generated headers, docs, interfaces, or transform libraries.

## Dependencies
Depends on the named child directories existing and containing valid CMake configuration. It also relies on the parent MLIR CMake environment providing normal `add_subdirectory` semantics and MLIR macros in child files.

## Integration Points
This is the aggregation point for Transform dialect include/build generation. Removing a child directory from this file can make generated includes or extension docs unavailable to the rest of MLIR.

## Risks
Ordering is simple but still relevant if child directories rely on generated targets from earlier directories. Adding a new extension requires adding a matching subdirectory here or it will not be configured.

## Test/Build Signals
The primary signal is successful CMake configuration and generation of all Transform dialect child targets. Missing generated headers from transform extensions often indicate this file or a child `CMakeLists.txt` was not included.
