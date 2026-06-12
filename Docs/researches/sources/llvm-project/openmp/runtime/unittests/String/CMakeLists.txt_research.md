# Research: sources/llvm-project/openmp/runtime/unittests/String/CMakeLists.txt

## Purpose

register the string utility unit-test binary that exercises `kmp_str.h` helpers through the OpenMP runtime unit-test infrastructure.

## Important APIs and Data Structures

The only API used directly is `add_openmp_unittest(StringTests TestKmpStr.cpp)`. That helper is defined by the parent `runtime/unittests/CMakeLists.txt` and wraps LLVM's gtest target setup while linking against the special `omp_testing` runtime library.

## Control Flow

During CMake configuration, this subdirectory is reached from the parent unit-test file. The helper creates the `StringTests` executable from `TestKmpStr.cpp`, attaches it to the `OpenMPUnitTests` aggregate target, links it with `omp_testing`, and adds the appropriate gtest libraries.

## Dependencies

CMake commands/functions: `add_openmp_unittest`. It depends on the parent directory having already created the `OpenMPUnitTests` target, `omp_testing` library, and gtest linkage policy.

## Integration Points

This integrates the string tests into the OpenMP unit-test build graph. The resulting target participates in `check-libomp-unit` through the parent lit suite configuration rather than defining a separate lit configuration here.

## Risks

Because this file is intentionally tiny, its correctness depends on the parent helper contract. Renaming `TestKmpStr.cpp`, changing the helper signature, or moving this subdirectory without updating the parent `add_subdirectory(String)` would silently disconnect the string utility tests.

## Test and Build Signals

Build signal is successful generation and compilation of the `StringTests` target. Test signal is execution of the gtest cases in `TestKmpStr.cpp` as part of `check-libomp-unit`.
