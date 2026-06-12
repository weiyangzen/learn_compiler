# Research: sources/llvm-project/third-party/benchmark/cmake/CXXFeatureCheck.cmake

## Purpose

`CXXFeatureCheck.cmake` compiles and, when possible, runs small C++ probe programs to detect platform features needed by Google Benchmark.

## Important APIs and Data Structures

The main API is `cxx_feature_check(FILE [EXTRA_CMAKE_FLAGS])`. It maps the file name to `HAVE_<FEATURE>` and intermediate cache variables `COMPILE_HAVE_<FEATURE>` and `RUN_HAVE_<FEATURE>`.

## Control Flow

The function lowercases the probe file name, checks whether the feature was preset, builds feature-check CMake flags, then uses `try_run()` for native builds or `try_compile()` for cross builds. A zero run result defines `HAVE_<FEATURE>` and adds a preprocessor definition.

## Dependencies

It depends on CMake `try_run`/`try_compile`, probe source files under `cmake/`, `BENCHMARK_CXX_LINKER_FLAGS`, and `BENCHMARK_CXX_LIBRARIES`.

## Integration Points

The benchmark top-level CMake uses it to detect regex backends, steady clock support, pthread affinity, and thread-safety attributes.

## Risks

Cross-compiling cannot execute probes, so the module infers run state from compile success and warns. Feature checks can be skewed by missing linker flags or incompatible runtime libraries.

## Test and Build Signals

Signals include status lines for each feature, `HAVE_STD_REGEX`/`HAVE_POSIX_REGEX` style definitions, and successful compilation of benchmark sources that depend on the selected feature.
