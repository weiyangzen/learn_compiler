# Research: sources/llvm-project/mlir/examples/toy/Ch5/include/CMakeLists.txt

## Purpose
Delegates Chapter 5 include-tree generation to the `toy` subdirectory.

## Important APIs/data structures
Contains a single `add_subdirectory(toy)` command.

## Control flow
During CMake configuration, control enters `include/toy/CMakeLists.txt`, where Toy dialect and shape inference interface TableGen outputs are generated.

## Dependencies
Depends on the `toy` include subdirectory existing and defining the generated targets required by the chapter build.

## Integration points
Connected to `Ch5/CMakeLists.txt` through `add_subdirectory(include)`. It keeps generated header declarations scoped under the include tree.

## Risks
The file is intentionally minimal; any missing generated target must be fixed in the nested `toy` CMake file rather than here.

## Test/build signals
Successful CMake configuration should descend into `include/toy` and make `ToyCh5OpsIncGen` plus `ToyCh5ShapeInferenceInterfaceIncGen` available.
