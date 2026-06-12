# Research: sources/llvm-project/mlir/unittests/Support/CMakeLists.txt

## Purpose
This CMake file defines `MLIRSupportTests`, the unit-test target for standalone MLIR support utilities.

## Important APIs and Data Structures
`add_mlir_unittest` and `target_link_libraries` build tests for complex numbers, cyclic replacement caches, indented streams, and storage uniquing.

## Control Flow
CMake gathers four support test files into one target and links it against `MLIRSupport`.

## Dependencies
Depends only on the MLIR support library beyond the test framework.

## Integration Points
The target adds low-level support utility coverage to the MLIR unittest build.

## Risks
Support utilities are used broadly; build breaks here can indicate accidental dependencies creeping into nominally standalone support code.

## Test and Build Signals
`MLIRSupportTests` build success and passing support GoogleTests are the relevant signals.
