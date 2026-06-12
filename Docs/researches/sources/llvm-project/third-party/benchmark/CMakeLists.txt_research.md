# Research: sources/llvm-project/third-party/benchmark/CMakeLists.txt

## Purpose

`CMakeLists.txt` is the top-level build configuration for the vendored Google Benchmark library.

## Important APIs and Data Structures

It declares project `benchmark` version `1.8.3`, options such as `BENCHMARK_ENABLE_TESTING`, `BENCHMARK_ENABLE_EXCEPTIONS`, `BENCHMARK_ENABLE_LTO`, `BENCHMARK_USE_LIBCXX`, `BENCHMARK_BUILD_32_BITS`, `BENCHMARK_ENABLE_INSTALL`, `BENCHMARK_ENABLE_GTEST_TESTS`, and `BENCHMARK_ENABLE_LIBPFM`, plus variables for version normalization, compiler standards, feature probes, and linker libraries.

## Control Flow

Configuration sets policy/version, adjusts options for compiler/platform, determines whether assembly tests can run, imports helper modules, computes git/project version strings, applies compiler warning/LTO/coverage/libc++ flags, runs regex/steady-clock/pthread-affinity feature checks, optionally finds libpfm, adds `src`, and conditionally configures testing and GoogleTest.

## Dependencies

It depends on CMake 3.10+, helper modules in `cmake/`, Threads, optional FileCheck, optional PFM, optional bundled or system GoogleTest, and compiler support for C++11 or C++14 on MSVC-style toolchains.

## Integration Points

This file integrates Google Benchmark into standalone builds and LLVM's third-party subtree, exposing the `src` library and optional `test` directory.

## Risks

Compiler flag probing and warning-as-error behavior can break on newer compilers. Feature checks may be difficult under cross-compilation. Downloading dependencies is optional and controlled by `BENCHMARK_DOWNLOAD_DEPENDENCIES`.

## Test and Build Signals

Signals include successful feature checks for at least one regex backend, `HAVE_STEADY_CLOCK`, `HAVE_PTHREAD_AFFINITY` when supported, built benchmark targets, and passing gtest/assembly tests when enabled.
