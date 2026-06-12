# Research: sources/llvm-project/mlir/test/lib/Dialect/Tosa/CMakeLists.txt

## Purpose
This CMake file builds the TOSA test pass library.

## Important APIs/Data Structures
It defines `MLIRTosaTestPasses` from `TosaTestPasses.cpp` and `TestAvailability.cpp`, excludes it from `libMLIR`, adds TOSA transform header dirs, and depends on `MLIRTosaPassIncGen`.

## Control Flow
CMake declares the target, ensures generated TOSA pass includes are available, then links required MLIR libraries.

## Dependencies
Explicit dependencies include `MLIRFuncDialect`, `MLIRPass`, `MLIRTosaDialect`, and `MLIRTransformUtils`.

## Integration Points
The library contributes test-only passes for TOSA availability reporting and quant utility API coverage to MLIR test tools.

## Risks
Because it is excluded from `libMLIR`, tools must link it directly. Missing `MLIRTosaPassIncGen` or transform header path updates will break builds.

## Test and Build Signals
Build signal is compilation/linking of the TOSA test passes. Lit signal comes from running pass arguments registered by the two C++ files.
