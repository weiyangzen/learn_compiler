# Research: sources/llvm-project/mlir/lib/Dialect/Shape/CMakeLists.txt

## Purpose
This CMake file is the top-level build entry for the MLIR Shape dialect subtree.

## Important APIs/data structures
It adds two subdirectories: `IR` and `Transforms`.

## Control flow
CMake descends into the Shape dialect IR build first and then the Shape transforms build through the listed subdirectories.

## Dependencies
This file has no direct library dependencies. Dependency details are delegated to the nested CMake files.

## Integration points
The file connects Shape dialect libraries to the broader MLIR build. The listed `IR` subdirectory contains the dialect library declaration, while `Transforms` contains transformation support outside this listed subset.

## Risks
Removing or renaming either subdirectory entry drops that part of the Shape dialect from the configured build. Since this file is only a dispatcher, behavioral changes live in child CMake files.

## Test/build signals
Build configuration should visit both subdirectories. A full MLIR build should produce the Shape dialect IR target and any configured Shape transform targets.
