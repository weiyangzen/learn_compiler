# Research: sources/llvm-project/mlir/unittests/Rewrite/CMakeLists.txt

## Purpose
This CMake file defines `MLIRRewriteTests`, the unit-test target for rewrite and pattern-applicator behavior.

## Important APIs and Data Structures
`add_mlir_unittest` and `target_link_libraries` configure the target and link rewrite libraries.

## Control Flow
CMake builds `PatternBenefit.cpp` into `MLIRRewriteTests` and links against `MLIRRewrite` and `MLIRTransformUtils`.

## Dependencies
Depends on MLIR rewrite infrastructure and transform utilities.

## Integration Points
The target wires pattern benefit tests into the MLIR unittest suite.

## Risks
A missing transform utility dependency can surface as link failures even though the source file is small.

## Test and Build Signals
Successful build of `MLIRRewriteTests` and passing rewrite GoogleTests are the expected signals.
