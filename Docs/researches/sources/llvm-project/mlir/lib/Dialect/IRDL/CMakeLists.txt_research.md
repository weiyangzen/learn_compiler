# Research: sources/llvm-project/mlir/lib/Dialect/IRDL/CMakeLists.txt

## Purpose
Defines the `MLIRIRDL` dialect library, grouping IRDL IR definitions, verifier construction, symbol lookup, and dynamic dialect loading.

## Important APIs/data structures
The target compiles `IR/IRDL.cpp`, `IR/IRDLOps.cpp`, `IRDLLoading.cpp`, `IRDLSymbols.cpp`, and `IRDLVerifiers.cpp`. It declares tablegen dependencies for IRDL ops, types, and dialect includes.

## Control Flow
CMake creates the dialect library, wires generated include dependencies, links public MLIR libraries, and descends into the `IR` subdirectory.

## Dependencies
Public link dependencies are `MLIRDialect`, `MLIRIR`, `MLIRInferTypeOpInterface`, and `MLIRSideEffectInterfaces`.

## Integration Points
This build target is the central library consumed by tools that parse IRDL, load dynamic dialects, or verify IRDL-defined operations/types/attributes.

## Risks
Because IRDL relies on generated declarations, missing `DEPENDS` entries can produce nondeterministic build failures. New source files in this directory must be added here.

## Test/build signals
The main signals are successful generation of IRDL inc files, library linkage, and downstream tests that instantiate the IRDL dialect.
