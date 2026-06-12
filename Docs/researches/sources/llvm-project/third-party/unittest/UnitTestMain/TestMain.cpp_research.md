# Research: sources/llvm-project/third-party/unittest/UnitTestMain/TestMain.cpp

## Purpose
This file provides LLVM's custom GoogleTest/GoogleMock unit-test entry point for non-runtimes builds.

## Important APIs/data structures
It defines the global `const char *TestMainArgv0` for tests that need to re-execute themselves. The main API is `int main(int argc, char **argv)`.

## Control flow
`main` installs LLVM stack-trace handling unless `LLVM_PROGRAM_TEST_NO_STACKTRACE_HANDLER` is set, initializes GoogleMock and GoogleTest with `testing::InitGoogleMock`, parses LLVM command-line options, saves `argv[0]`, applies Windows error-reporting suppression when built on Windows, and finally returns `RUN_ALL_TESTS()`.

## Dependencies
The file includes LLVM `CommandLine` and `Signals` support, `gmock/gmock.h`, `gtest/gtest.h`, `<stdlib.h>`, and Windows/MSVC headers when relevant.

## Integration points
`third-party/unittest/CMakeLists.txt` uses this file as `gtest_main_src` for normal LLVM builds. It provides consistent LLVM command-line and crash-reporting behavior for all unit-test binaries that link `default_gtest_main`.

## Risks
Tests that intentionally exercise signal handling must opt out through `LLVM_PROGRAM_TEST_NO_STACKTRACE_HANDLER`. Parsing LLVM command-line options after GoogleMock initialization means both frameworks can consume arguments; ordering changes could break test flags. Windows error-mode behavior is intentionally process-wide.

## Test/build signals
Signals are unit-test binaries starting successfully, accepting GoogleTest/GoogleMock and LLVM command-line flags, producing LLVM stack traces on crashes by default, and respecting the environment opt-out.
