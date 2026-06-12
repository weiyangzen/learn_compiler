# Research: sources/llvm-project/orc-rt/unittests/Inputs/NativeDylibManagerTestLib.cpp

## Purpose
Provides a tiny shared-library fixture for dynamic-library manager tests.

## Important APIs and Data Structures
Exports `NativeDylibManagerTestFunc` returning `42` and `NativeDylibManagerTestFunc2` returning `7` with `TEST_EXPORT` visibility.

## Control Flow
When built as a shared library, tests load it through `NativeDylibManager`, look up the exported symbols, cast them to callable functions, and verify return values.

## Dependencies
Depends on `TEST_EXPORT` being supplied by build configuration or compiler visibility settings.

## Integration Points
Integrated by `unittests/CMakeLists.txt` as `NativeDylibManagerTestLib`, with `CoreTests` depending on it.

## Risks
Risks include symbol visibility problems, platform naming/path differences, and fixture return values drifting from test expectations.

## Test and Build Signals
Signals are successful shared-library build and NativeDylibManager lookup tests returning `42` and `7`.
