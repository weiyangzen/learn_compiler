# Research: sources/llvm-project/mlir/lib/Dialect/Quant/CMakeLists.txt

## Purpose
This top-level CMake file registers the Quant dialect subdirectories for IR, transforms, and utilities.

## Important APIs/data structures
The file uses three `add_subdirectory` calls: `IR`, `Transforms`, and `Utils`. There are no C++ APIs or runtime data structures.

## Control Flow
During CMake configuration, the build enters the Quant IR directory first, then transform and utility directories, making the dialect library available before dependent libraries are configured.

## Dependencies
It depends on the corresponding subdirectory CMake files and the parent MLIR CMake environment.

## Integration Points
This file is the build entry point for `MLIRQuantDialect`, `MLIRQuantTransforms`, and `MLIRQuantUtils`. Downstream components only see these libraries if this top-level subtree is added.

## Risks
Missing a subdirectory here would silently omit a whole Quant component from the build. New Quant subtrees require explicit additions.

## Test/build signals
The primary signal is successful CMake configuration and availability of Quant IR, transform, and utility targets. Missing target errors in downstream links indicate this wiring may be incomplete.
