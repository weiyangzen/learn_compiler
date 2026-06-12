# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/CMakeLists.txt

## Purpose
This top-level CMake file wires the SparseTensor dialect subtree into the MLIR build by adding its major implementation subdirectories.

## Important APIs/data structures
It uses `add_subdirectory` for `IR`, `Pipelines`, `TransformOps`, `Transforms`, and `Utils`.

## Control Flow
CMake descends into each SparseTensor subdirectory, where concrete targets are declared. This file does not create libraries directly.

## Dependencies
Dependencies are delegated to the child CMake files. The order places IR before higher-level pipeline, transform-op, transform, and utility directories, matching the usual dependency direction from dialect definitions to consumers.

## Integration Points
This file is the build entry for SparseTensor dialect IR, pipelines, transform dialect extensions, conversion/optimization passes, and utility libraries. Parent MLIR builds include this directory to expose SparseTensor functionality.

## Risks
If a subdirectory is omitted here, its targets disappear from normal builds. Cross-subdirectory dependencies must be managed in child files; this top-level file gives no direct dependency guarantees beyond traversal.

## Test/build signals
Successful CMake configuration should show SparseTensor IR, pipeline, transform-op, transform, and utility targets. Build and install tests should ensure all intended SparseTensor components remain reachable.
