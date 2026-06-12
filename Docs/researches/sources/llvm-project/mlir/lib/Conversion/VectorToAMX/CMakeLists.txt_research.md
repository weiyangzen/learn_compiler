# Research: sources/llvm-project/mlir/lib/Conversion/VectorToAMX/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRVectorToAMX` conversion library, which builds the Vector-to-AMX lowering implementation from `VectorToAMX.cpp`.

## Important APIs/data structures
The build rule uses `add_mlir_conversion_library`, includes the VectorToAMX conversion header directory, and depends on `MLIRConversionPassIncGen` for generated pass declarations.

## Control Flow
There is no runtime control flow in this file. At build time it creates the conversion library and declares the dialect and transform utilities required by the AMX lowering implementation.

## Dependencies
Public link dependencies are `MLIRAffineUtils`, `MLIRArithDialect`, `MLIRLinalgUtils`, `MLIRMemRefDialect`, `MLIRSCFDialect`, `MLIRTransforms`, `MLIRVectorDialect`, and `MLIRX86Dialect`.

## Integration Points
The target is consumed by MLIR tools or aggregate libraries that expose vector-to-AMX lowering passes. It connects vector operations with X86 AMX dialect support plus loop, memref, affine, and linalg utilities.

## Risks
Because only the CMake file is in scope for this work item, behavior details live in `VectorToAMX.cpp` outside the allowed research set. Dependency changes in that implementation must be mirrored here or link errors will result.

## Test/build signals
The main signal is successful build and linkage of `MLIRVectorToAMX`. Conversion tests should be owned by the implementation file and should detect missing dialect dependencies through pass execution or link failures.
