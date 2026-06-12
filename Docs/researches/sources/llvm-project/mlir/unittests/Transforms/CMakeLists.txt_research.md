# Research: sources/llvm-project/mlir/unittests/Transforms/CMakeLists.txt

## Purpose
This CMake file defines `MLIRTransformsTests`, the unit-test target for transform infrastructure tests.

## Important APIs and Data Structures
`add_mlir_unittest` and `target_link_libraries` configure transform tests.

## Control Flow
CMake builds `Canonicalizer.cpp` and `DialectConversion.cpp`, then links parser and transform libraries.

## Dependencies
Depends on `MLIRParser` and `MLIRTransforms`.

## Integration Points
The target adds transform behavior tests to the MLIR unittest suite.

## Risks
Transform tests instantiate parsing and rewrite infrastructure; missing parser linkage can break otherwise unrelated transform tests.

## Test and Build Signals
`MLIRTransformsTests` building and passing its GoogleTests are the expected signals.
