# Research: sources/llvm-project/openmp/tools/omptest/CMakeLists.txt

## Purpose
This CMake file builds the `omptest` shared library, optionally with GoogleTest support, standalone support, install rules, and unit-test discovery.

## Important APIs/data structures
Important options are `LIBOMPTEST_BUILD_STANDALONE`, `LIBOMPTEST_BUILD_UNITTESTS`, and `LIBOMPTEST_INSTALL_COMPONENTS`. `OMPTEST_HEADERS` lists public headers. The `omptest` target includes headers and source files for internal events, logging, assertions, callback handling, and test runners.

## Control flow
Configuration exits early when OMPT or LLVM tests are disabled, and also exits when the OpenMP runtime is not in the supported bootstrap mode. It creates `omptest` as a shared library, chooses GoogleTest or standalone mode, adds dependencies on C++ runtime targets when present, registers a meta dependency, sets include directories and C++17, configures package files, installs components if requested, and adds unit tests when enabled.

## Dependencies
It depends on OpenMP CMake variables and helpers such as `LIBOMP_OMPT_SUPPORT`, `LLVM_INCLUDE_TESTS`, `HAVE_LLVM_LIT`, `LIBOMP_INCLUDE_DIR`, `openmp_register_meta_dep`, and install path variables. The GoogleTest mode depends on `default_gtest` and `Threads::Threads`.

## Integration points
The target exports headers for consumers and can install as `omptest::omptest`. It also integrates with `check-openmp` through optional unit test subdirectory discovery.

## Risks
Only bootstrap runtime builds are supported, so standalone-looking configurations may silently skip. Mixing standalone and unit tests disables true standalone mode and emits a warning.

## Test/build signals
Successful configuration reports either `omptest build mode: GTest-based` or `standalone`, creates `libomptest`, and optionally registers the `test` subdirectory.
