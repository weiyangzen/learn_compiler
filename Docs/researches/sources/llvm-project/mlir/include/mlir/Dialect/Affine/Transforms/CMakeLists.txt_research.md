# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/Transforms/CMakeLists.txt

## Purpose
Configures TableGen generation for Affine pass declarations, C API wrappers, and pass documentation.

## Important APIs/data structures
Generates `Passes.h.inc`, `Passes.capi.h.inc`, and `Passes.capi.cpp.inc` from `Passes.td`, registers `MLIRAffinePassIncGen`, and emits `AffinePasses` docs.

## Control flow
CMake sets target definitions to `Passes.td`, runs pass declaration and C API generation, creates the TableGen target, and runs pass doc generation.

## Dependencies
Uses MLIR pass TableGen CMake macros.

## Integration points
`Passes.h` includes generated declarations/registration; implementation files and C bindings use the generated C API outputs.

## Risks
Pass name/prefix mismatches would affect generated symbols. Missing generated target dependencies can break consumers in parallel builds.

## Test/build signals
Build should produce pass include/C API files and docs. Adding or changing a pass option in `Passes.td` should update generated command-line plumbing.
