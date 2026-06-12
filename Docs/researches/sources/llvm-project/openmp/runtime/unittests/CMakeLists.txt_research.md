# Research: sources/llvm-project/openmp/runtime/unittests/CMakeLists.txt

## Purpose

configure libomp unit-test targets and a testing `omp_testing` library that exports internal runtime symbols.

## Important APIs and Data Structures

`OpenMPUnitTests`, `omp_testing`, `add_openmp_unittest()`, `configure_lit_site_cfg()`, and `add_openmp_testsuite(check-libomp-unit, ...)`. Declared functions/classes/tests include `add_openmp_unittest`.

## Control Flow

The file exits on Windows/stub builds, ensures gtest is available, builds `omp_testing` from `obj.omp`, defines the unit-test helper function, configures lit, registers the unit-test suite, and adds the `String` subdirectory.

## Dependencies

CMake commands/functions: `add_custom_target`, `set_target_properties`, `if`, `message`, `return`, `endif`, `if`, `else`, `build_gtest`, `endif`, `libomp_get_ldflags`, `libomp_get_libflags`.

## Integration Points

This integrates with the OpenMP/LLVM CMake build graph and lit test registration.

## Risks

CMake variable scope and optional target existence are the main risks; this file must remain compatible with both in-tree LLVM project builds and runtimes builds where some dependencies are absent.

## Test and Build Signals

Build signal is successful compilation of this source in its parent test/build context.
