# Research: sources/llvm-project/mlir/lib/CAPI/Transforms/CMakeLists.txt

## Purpose
This CMake file defines `MLIRCAPITransforms`, the C API library for MLIR transform pass constructors and rewrite/dialect-conversion utilities.

## Important APIs/data structures
The build API is `add_mlir_upstream_c_api_library`. The library compiles `Passes.cpp` and `Rewrite.cpp`, and publicly links `MLIRIR`, `MLIRTransforms`, and `MLIRTransformUtils`.

## Control Flow
CMake compiles the generated-pass wrapper translation unit and the manual rewrite wrapper translation unit into a single C API library, then links the transform infrastructure dependencies.

## Dependencies
The target depends on core IR, transform passes, and transform utility libraries. `Rewrite.cpp` also relies on dialect conversion, greedy rewrite, frozen pattern set, and pattern rewrite support through those linked libraries.

## Integration Points
`MLIRCAPITransforms` is used by `MLIRCAPIRegisterEverything` and by C embedders that need pass factories, rewrite pattern sets, greedy pattern application, or dialect conversion from C.

## Risks
Generated pass wrappers in `Passes.cpp` depend on TableGen-produced include files being available. If `Rewrite.cpp` grows dependencies beyond `MLIRTransforms` and `MLIRTransformUtils`, this CMake target must be updated.

## Test/build signals
The main signal is successful build and link of `MLIRCAPITransforms`. Runtime tests should create generated passes, build rewrite pattern sets, run greedy rewrites, and perform partial/full conversions.
