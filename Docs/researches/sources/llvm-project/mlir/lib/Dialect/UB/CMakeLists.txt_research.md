# Research: sources/llvm-project/mlir/lib/Dialect/UB/CMakeLists.txt

## Purpose
Adds the UB dialect IR subdirectory to the MLIR build.

## Important APIs/data structures
This file has a single `add_subdirectory(IR)` directive.

## Control Flow
CMake descends into `lib/Dialect/UB/IR`, where the UB dialect library target is defined.

## Dependencies
No direct link dependencies are declared here; dependency management is delegated to the nested IR CMake file.

## Integration Points
This is the build entry point that makes UB dialect IR implementation visible to the broader `mlir/lib/Dialect` build tree.

## Risks
If omitted, the UB dialect implementation target would not be generated from this subtree, breaking users such as Vector dialect code that links `MLIRUBDialect`.

## Test/build signals
A configured build should include the `MLIRUBDialect` target from the IR subdirectory. Downstream link tests that depend on UB dialect validate this entry.
