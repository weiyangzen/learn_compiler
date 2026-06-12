# Research: sources/llvm-project/mlir/lib/Dialect/DLTI/TransformOps/CMakeLists.txt

## Purpose
This CMake file defines the DLTI transform dialect extension library.

## Important APIs/data structures
The target is `MLIRDLTITransformOps`, compiled from `DLTITransformOps.cpp` with generated dependency `MLIRDLTITransformOpsIncGen`.

## Control flow
CMake declares the dialect extension source, header directory, generated dependencies, and public link libraries needed by the transform op implementation.

## Dependencies
The target depends on and links `MLIRDLTIDialect`, `MLIRSideEffectInterfaces`, and `MLIRTransformDialect`.

## Integration points
Tools or libraries that want Transform dialect operations for DLTI queries link this target and register the extension from its implementation file.

## Risks
The target must stay aligned with generated transform op definitions. Missing transform or side effect interface linkage would surface as compile or link failures.

## Test/build signals
Building `MLIRDLTITransformOps` validates generated op inclusion and linkage. Transform dialect tests involving `transform.dlti.query` exercise this target.
