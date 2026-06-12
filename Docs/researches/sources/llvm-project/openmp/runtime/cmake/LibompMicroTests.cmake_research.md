# Research: sources/llvm-project/openmp/runtime/cmake/LibompMicroTests.cmake

## Purpose
This CMake file defines post-build micro tests that inspect the built runtime library for relocations, executable stack, dependencies, and touch/build sanity.

## Important APIs/Data Structures
- Key CMake functions/macros/targets referenced: `libomp_test_touch_recipe, LIBOMPIMP_OUTPUT_DIRECTORY, LIBOMP_OUTPUT_DIRECTORY, libomp_test_touch_targets, libomp_test_touch_compiler, libomp_test_touch_env, libomp_test_touch_dependencies, libomp_test_touch_exe, libomp_test_touch_out_flags, libomp_expected_library_deps, libomp-test-touch, libomp-test-relo`.
- Important configuration variables include: `LIBOMP_HAVE_M32_FLAG, LIBOMP_HWLOC_LIBRARY, LIBOMP_HWLOC_LIBRARY_DIR, LIBOMP_IMP_LIB_FILE, LIBOMP_IMP_LIB_TARGET, LIBOMP_LIB_FILE, LIBOMP_MIC_ARCH, LIBOMP_OUTPUT_DIRECTORY, LIBOMP_SHELL, LIBOMP_SRC_DIR, LIBOMP_STATS, LIBOMP_TOOLS_DIR, LIBOMP_USE_HWLOC, LIBOMP_USE_STDCPPLIB`.
- Primary command families used: `add_custom_command, add_custom_target`.
- Included helper modules: `none`.

## Control Flow
CMake evaluates this file during OpenMP runtime configuration. It derives or validates cache variables, conditionally enables languages or features, creates generated files/targets, and passes resulting paths and feature flags to child directories or parent scopes. Platform branches select different behavior for Unix, Windows, Apple, AIX, WebAssembly, ARM64X, and other architecture-specific cases when present.

## Dependencies
The file depends on the surrounding LLVM/OpenMP CMake variables, helper modules under `runtime/cmake`, generated source templates under `runtime/src/include` or module templates, Python tools for generated files when referenced, and compiler/linker feature checks from CMake.

## Integration Points
Its outputs feed the libomp runtime target, headers consumed by Clang and OpenMP tests, install/export layout, and OMPD/OMPT availability. Parent OpenMP CMake logic consumes variables placed in parent scope such as library/include directories and support toggles.

## Risks
CMake cache variables can persist across builds and mask changes. Cross-compilation, Windows import-library handling, architecture detection, and optional OMPT/OMPD/hwloc/profiling paths are sensitive to toolchain capabilities. Generated-file dependencies must be complete or incremental builds can use stale headers/modules.

## Test/Build Signals
Configuration success, generated headers/modules, and the `omp` target are the main build signals. Runtime-specific checks are added through `add_subdirectory(test)`, `add_subdirectory(unittests)`, or micro-test targets when those commands are present; failures typically appear during CMake configure, build, install, or lit test setup.
