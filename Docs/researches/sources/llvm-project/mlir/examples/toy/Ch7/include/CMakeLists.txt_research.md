# Research: sources/llvm-project/mlir/examples/toy/Ch7/include/CMakeLists.txt

## Purpose
Delegates chapter 7 include-tree build configuration to the `toy` subdirectory.

## Important APIs/Data Structures
Contains a single `add_subdirectory(toy)` command.

## Control Flow
CMake descends into `include/toy`, where operation and interface TableGen generation is configured.

## Dependencies
Depends on the sibling `toy/CMakeLists.txt` file existing and being valid CMake.

## Integration Points
Reached from `Ch7/CMakeLists.txt` via `add_subdirectory(include)`. It connects the chapter-level build to generated Toy dialect headers.

## Risks
Minimal local risk; removal or renaming of `include/toy` breaks generated dialect/interface targets for the chapter.

## Test/Build Signals
Successful CMake configuration should include the `ToyCh7OpsIncGen` and `ToyCh7ShapeInferenceInterfaceIncGen` targets produced in the child directory.
