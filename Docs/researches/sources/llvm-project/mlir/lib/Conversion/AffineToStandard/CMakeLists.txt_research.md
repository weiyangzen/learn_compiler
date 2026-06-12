# Research: sources/llvm-project/mlir/lib/Conversion/AffineToStandard/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRAffineToStandard` conversion library for the affine-to-standard lowering implementation.

## Important APIs/data structures

- `add_mlir_conversion_library(MLIRAffineToStandard ...)` creates the library target.
- `AffineToStandard.cpp` is the only source file.
- `ADDITIONAL_HEADER_DIRS` exposes the public conversion headers.
- `DEPENDS MLIRConversionPassIncGen` ensures generated pass declarations are ready.
- Public link libraries list the dialects and transform utilities used by the implementation.

## Control Flow

The target is configured with source, generated-pass dependency, and public link libraries. Consumers linking `MLIRAffineToStandard` receive access to affine, arith, memref, pass, SCF, transform, and vector dependencies needed by the conversion code.

## Dependencies

Dependencies are `MLIRAffineDialect`, `MLIRAffineTransforms`, `MLIRAffineUtils`, `MLIRArithDialect`, `MLIRIR`, `MLIRMemRefDialect`, `MLIRPass`, `MLIRSCFDialect`, `MLIRTransforms`, and `MLIRVectorDialect`.

## Integration Points

The library is linked into MLIR tools and conversion pipelines that need the generated `LowerAffine` pass or the pattern population functions declared by the AffineToStandard conversion headers.

## Risks

If affine utility or dialect dependencies are removed, the implementation may still compile in some configurations but fail to link in tools that instantiate the pass. Missing generated-pass dependency would break inclusion of `Passes.h.inc`.

## Test/build signals

Successful build of `MLIRAffineToStandard` is the primary build signal. Running MLIR conversion tests that invoke lower-affine validates that linked dialects and generated pass definitions are available.
