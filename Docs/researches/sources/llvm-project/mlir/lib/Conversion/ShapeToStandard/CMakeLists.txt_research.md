# Research: sources/llvm-project/mlir/lib/Conversion/ShapeToStandard/CMakeLists.txt

## Purpose
This CMake file defines TableGen generation and the `MLIRShapeToStandard` conversion library.

## Important APIs/data structures
It sets `ShapeToStandard.td` as the TableGen source, generates `ShapeToStandard.cpp.inc` with `-gen-rewriters`, creates the public target `ShapeToStandardIncGen`, and builds `ConvertShapeConstraints.cpp` plus `ShapeToStandard.cpp`.

## Control Flow
CMake first generates declarative rewrite patterns from TableGen, then builds the conversion library with dependencies on both pass generation and generated shape rewrite patterns.

## Dependencies
The library links Arith, IR, Shape, Tensor, Pass, SCF, and Transforms, plus LLVM Core. It depends on `MLIRConversionPassIncGen` and `ShapeToStandardIncGen`.

## Integration Points
The generated include is consumed by both shape-to-standard lowering and shape-constraint conversion. The library provides passes and pattern population APIs for lowering shape dialect constructs into standard MLIR dialects.

## Risks
If `ShapeToStandardIncGen` is omitted or stale, both C++ sources that include `ShapeToStandard.cpp.inc` fail. Link dependencies must cover both generated patterns and manually coded conversions.

## Test/build signals
Build should verify TableGen output and library compilation. Conversion tests should exercise both declarative constraint rewrites and manual shape op lowerings.
