# Research: sources/llvm-project/mlir/lib/Conversion/MathToLibm/CMakeLists.txt

## Purpose
This file defines the `MLIRMathToLibm` library that rewrites Math dialect operations into calls to standard libm-style functions.

## Important APIs/data structures
The target uses `add_mlir_conversion_library` with `MathToLibm.cpp`, exports the MathToLibm conversion include directory, and depends on generated conversion pass definitions.

## Control flow
CMake creates the library, links LLVM `Core`, and exposes dialects/utilities required for scalarization, promotion, function declaration, and conversion.

## Dependencies
Public MLIR dependencies include Arith, DialectUtils, Func, LLVM dialect, Math, Pass, TransformUtils, Vector dialect, and VectorUtils. The LLVM dialect dependency is needed for attributes such as `readnone` on generated function declarations.

## Integration points
Consumers link this target to run the Math-to-Libm pass or to use the pattern population API. The Func dialect dependency reflects the generated libm declarations and calls that later pipelines must lower.

## Risks
The target name suggests libm runtime integration, but CMake only links MLIR infrastructure, not an actual platform math library. Final native linking must still provide functions such as `sin`, `sinf`, `pow`, and `powf`.

## Test/build signals
Build success requires all listed dialects and generated pass declarations. End-to-end tests should include both MLIR conversion output and native/link-stage checks when lowered all the way to executable code.
