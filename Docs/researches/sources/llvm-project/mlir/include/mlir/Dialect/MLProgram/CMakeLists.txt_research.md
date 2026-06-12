# Research: sources/llvm-project/mlir/include/mlir/Dialect/MLProgram/CMakeLists.txt

## Purpose
This CMake file registers the MLProgram include subtree by adding its `IR` and `Transforms` subdirectories. It is the top-level build entry for MLProgram dialect headers and generated include artifacts.

## Important APIs/data structures
The file uses `add_subdirectory(IR)` and `add_subdirectory(Transforms)`. There are no C++ APIs or data structures here; the relevant build data is the subdirectory graph.

## Control flow
During CMake configuration, control descends first into the IR build definitions and then into transform pass definitions. Those child files define TableGen targets, generated headers, generated docs, and pass declaration artifacts.

## Dependencies
This file depends on the child directories existing and containing valid CMake files. It also depends on the surrounding MLIR CMake infrastructure that provides MLIR-specific macros in those children.

## Integration points
The file integrates the MLProgram dialect with the broader MLIR include build. Removing either subdirectory would disconnect generated operation/type/attribute headers or generated transform pass declarations from the build.

## Risks
The file is minimal, so risk is mostly omission: adding a new MLProgram include sub-area requires updating this top-level file if it needs CMake participation. Reordering is unlikely to matter here, but child targets may assume MLIR TableGen macros are available.

## Test/build signals
The primary signal is successful CMake configuration and generation of the MLProgram IR and transform targets. A missing child directory or malformed child CMake file would fail at configure time.
