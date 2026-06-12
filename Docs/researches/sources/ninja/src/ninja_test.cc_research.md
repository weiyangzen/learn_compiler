# Research: sources/ninja/src/ninja_test.cc

## Purpose
Provides the GoogleTest entry point for Ninja's unit-test binary.

## Important APIs/Data Structures
- `testing::InitGoogleTest`.
- `RUN_ALL_TESTS`.

## Control Flow
`main` initializes GoogleTest with command-line arguments and returns the aggregate test result.

## Dependencies
Depends only on `<gtest/gtest.h>`.

## Integration Points
Links with the many `*_test.cc` files in the Ninja test suite, including the listed lexer, parser, state, status, JSON, string-piece, missing-deps, jobserver, and MSVC helper tests.

## Risks
No custom test environment or fixture setup is installed here; tests must manage their own temp files and platform state.

## Test/Build Signals
Successful build and execution of the test binary starts here. A nonzero exit code indicates one or more failed tests.
