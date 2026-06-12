# Research: sources/llvm-project/third-party/benchmark/cmake/GoogleTest.cmake

## Purpose

`GoogleTest.cmake` configures bundled or downloaded GoogleTest for Google Benchmark tests at CMake configure/build time.

## Important APIs and Data Structures

Important variables include `GOOGLETEST_PREFIX`, `GOOGLETEST_PATH`, `BENCHMARK_DOWNLOAD_DEPENDENCIES`, `GOOGLETEST_SOURCE_DIR`, `GOOGLETEST_BINARY_DIR`, and `GTEST_COMPILE_COMMANDS`. It creates or imports targets `gtest`, `gtest_main`, `gmock`, and `gmock_main`.

## Control Flow

The file configures a helper CMake project from `GoogleTest.cmake.in`, runs CMake and build steps in the prefix directory, includes generated gtest paths, adds the GoogleTest subdirectory, suppresses warnings on gtest/gmock targets, and marks their includes as system.

## Dependencies

It depends on CMake executable invocations, the template file, local or downloadable GoogleTest source, and benchmark CMake variables.

## Integration Points

The benchmark top-level test configuration includes this module when gtest-dependent tests are enabled and bundled gtest is requested.

## Risks

Configure-time builds and downloads can fail in restricted environments. Warning suppression is broad, and generated path files must match the template's expectations.

## Test and Build Signals

Signals include generated `googletest-paths.cmake`, available gtest/gmock targets, benchmark tests compiling, and CTest discovering/running gtest-based tests.
