# Research: sources/llvm-project/mlir/examples/standalone/test/CAPI/CMakeLists.txt

## Purpose
Builds the standalone C API test executable and aggregate library needed for it.

## Important APIs/Data Structures
Target `StandaloneCAPITestLib` via `add_mlir_aggregate`, executable `standalone-capi-test`, and linked libraries `StandaloneCAPITestLib`, `MLIRCAPIIR`, and `MLIRCAPIArith`.

## Control Flow
The file aggregates the standalone C API library, builds a C test executable, links it against the aggregate and MLIR C API libraries, and applies LLVM compile flags.

## Dependencies
Depends on `StandaloneCAPI`, MLIR C API libraries, LLVM executable helpers, and aggregate support.

## Integration Points
Integrated from standalone test CMake as a dependency of the lit suite.

## Risks
Aggregate-library setup must match C API symbol visibility expectations; otherwise C tests may compile but fail to link or load.

## Test/Build Signals
Signals are a built `standalone-capi-test` executable and successful C lit test execution.
