# Research: sources/llvm-project/mlir/examples/standalone/include/CMakeLists.txt

## Purpose
Delegates standalone generated include setup to the `Standalone` include subdirectory.

## Important APIs/Data Structures
`add_subdirectory(Standalone)`.

## Control Flow
CMake descends into the dialect include directory where tablegen targets and docs are declared.

## Dependencies
Depends on the parent standalone CMake setup and MLIR tablegen helpers.

## Integration Points
Integrated from the standalone project root before library sources so generated headers are available.

## Risks
No local conditionals; failures surface in the child `Standalone/CMakeLists.txt`.

## Test/Build Signals
Signal is successful configuration of the `Standalone` include/tablegen targets.
