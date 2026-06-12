# Research: sources/llvm-project/mlir/examples/toy/Ch6/include/CMakeLists.txt

## Purpose
Delegates Chapter 6 include-tree generation to the nested `toy` CMake directory.

## Important APIs/data structures
Contains `add_subdirectory(toy)`.

## Control flow
CMake descends into `include/toy`, where dialect, op, and shape inference interface TableGen outputs are generated.

## Dependencies
Depends on the local `toy` subdirectory and MLIR TableGen support configured by the parent.

## Integration points
Used by `Ch6/CMakeLists.txt` before compiling `toyc-ch6` sources that include generated headers.

## Risks
This file is only a dispatcher; generated target issues live in `include/toy/CMakeLists.txt`.

## Test/build signals
Successful configuration should expose the Chapter 6 generated include targets to the parent build.
