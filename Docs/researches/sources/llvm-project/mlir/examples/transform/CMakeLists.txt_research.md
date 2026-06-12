# Research: sources/llvm-project/mlir/examples/transform/CMakeLists.txt

## Purpose
This top-level CMake file groups the Transform dialect tutorial examples under one custom target.

## Important APIs/Data Structures
It defines the `TransformExample` custom target and assigns it to the `MLIR/Examples` folder. Its only structural APIs are `add_custom_target`, `set_target_properties`, and `add_subdirectory` for chapter directories.

## Control Flow
CMake evaluation creates the umbrella target first, then descends into `Ch2`, `Ch3`, and `Ch4`, where concrete libraries, generated headers, and example executables are defined.

## Dependencies
The file depends only on the surrounding LLVM/MLIR CMake environment where the custom-target and subdirectory commands are available. It does not include source files directly.

## Integration Points
Chapter-level CMake files add their `transform-opt-ch*` executables as dependencies of `TransformExample`, making this target the integration handle for building all tutorial binaries together.

## Risks
The main risk is target drift: if a chapter adds a new executable but does not add it as a dependency on `TransformExample`, this umbrella target will no longer represent the full tutorial set. Directory names are hard-coded.

## Test/Build Signals
Build success is visible through successful configuration of all three subdirectories and availability of the `TransformExample` target in the `MLIR/Examples` folder.
