# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Analysis/CMakeLists.txt

## Purpose
Builds the MLIR affine analysis library.

## Important APIs/data structures
Defines `MLIRAffineAnalysis` from affine analysis, affine structures, loop analysis, nested matcher, and analysis utilities sources.

## Control Flow
CMake declares one dialect library target with generated dependencies and public link libraries.

## Dependencies
Depends on `MLIRFuncOpsIncGen` and links Affine dialect, Analysis, Call interfaces, ControlFlow interfaces, DialectUtils, InferTypeOpInterface, SideEffectInterfaces, Presburger, and SCF dialect.

## Integration Points
The target supplies affine analysis functionality to affine transformations and other MLIR components needing polyhedral reasoning.

## Risks
Source membership affects which analysis APIs are available to downstream targets. Missing interface or Presburger dependencies will show up as link failures.

## Test/build signals
Successful build of `MLIRAffineAnalysis` and affine transformation tests that depend on loop/dependence analysis validate this build file.
