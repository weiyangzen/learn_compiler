# Research: sources/llvm-project/mlir/lib/Dialect/Math/Transforms/CMakeLists.txt

## Purpose
This file defines the `MLIRMathTransforms` library containing Math dialect rewrite patterns and passes.

## Important APIs/data structures
It uses `add_mlir_dialect_library` with `AlgebraicSimplification.cpp`, `ExpandOps.cpp`, `ExtendToSupportedTypes.cpp`, `PolynomialApproximation.cpp`, `SincosFusion.cpp`, and `UpliftToFMA.cpp`. It depends on `MLIRMathTransformsIncGen`.

## Control Flow
CMake creates the transform library target, ensures generated pass declarations are available, and links all transform sources into one library.

## Dependencies
The target links publicly against `MLIRArithDialect`, `MLIRComplexDialect`, `MLIRDialectUtils`, `MLIRIR`, `MLIRMathDialect`, `MLIRSCFDialect`, `MLIRPass`, `MLIRTransforms`, `MLIRX86Dialect`, and `MLIRVectorDialect`. These dependencies cover expansion patterns, conversion utilities, polynomial approximations, target-specific transforms, and pass infrastructure.

## Integration Points
Math pass registration and external clients use this target to access expansion, algebraic simplification, type legalization, sincos fusion, polynomial approximation, and FMA uplift patterns.

## Risks
The source list must stay synchronized with transform implementations. Public dependencies can grow transitively and affect downstream tools. Missing `MLIRMathTransformsIncGen` can break parallel builds for pass-base includes.

## Test/build signals
Successful build of `MLIRMathTransforms` validates generated pass includes and linked dialect dependencies. Pass pipeline tests for each transform source validate runtime behavior.
