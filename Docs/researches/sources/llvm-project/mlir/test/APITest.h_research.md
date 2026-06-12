# Research: sources/llvm-project/mlir/test/APITest.h

## Purpose
This header provides minimal registration and execution macros for C++ API unit tests whose outputs are checked with FileCheck.

## Important APIs/Data Structures
`test_detail::tests()` returns a static vector of test callbacks. `test_detail::TestRegistration` appends a callback during static initialization. `TEST_FUNC(name)` declares, registers, and defines a test function. `RUN_TESTS` iterates all registered functions.

## Control Flow
Each `TEST_FUNC` creates a static registration object that pushes the test into the local static vector before `main`. `RUN_TESTS` expands to an immediately invoked lambda that loops over the vector and calls every registered function in registration order.

## Dependencies
The header depends only on C++ standard `<functional>` and `<vector>`.

## Integration Points
It is included by MLIR API test executables that prefer simple macro registration over a larger testing framework. Output remains validated externally by lit/FileCheck.

## Risks
The `tests()` function is `static`, intentionally creating a separate registry per translation unit. That is suitable for single-file test executables but would surprise multi-TU aggregation. There is no built-in assertion or failure reporting beyond whatever tests print or throw.

## Test/Build Signals
Successful compilation of users of `TEST_FUNC`/`RUN_TESTS` is the build signal. Runtime validation comes from FileCheck patterns in the corresponding test source files.
