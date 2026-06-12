# Research: sources/llvm-project/mlir/examples/standalone/lib/CMakeLists.txt

## Purpose
Adds the standalone library implementation subdirectories.

## Important APIs/Data Structures
`add_subdirectory(CAPI)` and `add_subdirectory(Standalone)`.

## Control Flow
CMake descends into the C API and C++ dialect implementation directories.

## Dependencies
Depends on parent include/tablegen targets being available.

## Integration Points
Integrated from the standalone project root after include generation.

## Risks
No local logic; failures come from child targets.

## Test/Build Signals
Signals are configured `StandaloneCAPI` and `MLIRStandalone` targets.
