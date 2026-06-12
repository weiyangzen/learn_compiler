# Research: sources/llvm-project/mlir/include/mlir/Dialect/CMakeLists.txt

## Purpose
Lists all MLIR dialect include subdirectories that participate in the dialect TableGen/build graph.

## Important APIs/Data Structures
The data structure is the ordered set of `add_subdirectory` calls for dialects and shared dialect utilities, including Bufferization, Complex, ControlFlow, DLTI, EmitC, Func, GPU, and many others.

## Control Flow
CMake descends into each named dialect directory during configuration, allowing each dialect to define generated headers, docs, interfaces, and pass declarations.

## Dependencies
Depends on the presence of the listed subdirectories and the MLIR CMake helper macros available in child files.

## Integration Points
This file is the root integration point for dialect include generation under `mlir/include/mlir/Dialect`.

## Risks
Missing or stale entries can omit an entire dialect from generated-header targets. Ordering rarely matters, but generated target dependencies in child directories must still be complete.

## Test/Build Signals
Configuration should fail if a listed directory is missing. Build signals include successful generation of all dialect TableGen targets reachable from this directory.
