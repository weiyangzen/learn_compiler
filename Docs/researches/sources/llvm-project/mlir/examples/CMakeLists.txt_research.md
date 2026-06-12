# Research: sources/llvm-project/mlir/examples/CMakeLists.txt

## Purpose
Adds selected MLIR example subprojects to the build.

## Important APIs/Data Structures
`add_subdirectory(toy)`, `add_subdirectory(transform)`, `add_subdirectory(transform-opt)`, and `add_subdirectory(minimal-opt)`.

## Control Flow
The file is purely declarative: when examples are enabled by the parent build, CMake descends into each example directory in order.

## Dependencies
Depends on the parent MLIR build having already included MLIR CMake helpers and set example-related LLVM options.

## Integration Points
Integrated from the top-level MLIR CMake file when `LLVM_INCLUDE_EXAMPLES` is enabled.

## Risks
There is no local conditional logic; missing subdirectories or disabled dependencies surface as configure errors in child directories.

## Test/Build Signals
Signals are successful configuration of the toy, transform, transform-opt, and minimal-opt example targets.
