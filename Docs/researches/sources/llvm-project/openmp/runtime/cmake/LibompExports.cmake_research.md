# Research: sources/llvm-project/openmp/runtime/cmake/LibompExports.cmake

## Purpose
This CMake file copies built libraries, headers, and optional Fortran modules into the legacy `exports/` directory layout.

## Important APIs/Data Structures
- Key CMake functions/macros/targets referenced: `libomp_suffix, LIBOMP_SHORT_OS, libomp_platform, LIBOMP_EXPORTS_DIR, LIBOMP_EXPORTS_PLATFORM_DIR, LIBOMP_EXPORTS_CMN_DIR, LIBOMP_EXPORTS_INC_DIR, LIBOMP_EXPORTS_MOD_DIR, LIBOMP_EXPORTS_LIB_DIR, LIBOMP_OUTPUT_DIRECTORY, LIBOMPIMP_OUTPUT_DIRECTORY, TARGET`.
- Important configuration variables include: `LIBOMP_ARCH, LIBOMP_BASE_DIR, LIBOMP_EXPORTS_CMN_DIR, LIBOMP_EXPORTS_DIR, LIBOMP_EXPORTS_INC_DIR, LIBOMP_EXPORTS_LIB_DIR, LIBOMP_EXPORTS_MOD_DIR, LIBOMP_EXPORTS_PLATFORM_DIR, LIBOMP_FORTRAN_MODULES, LIBOMP_IMP_LIB_FILE, LIBOMP_IMP_LIB_TARGET, LIBOMP_MIC_ARCH, LIBOMP_OMPT_OPTIONAL, LIBOMP_OMPT_SUPPORT, LIBOMP_OUTPUT_DIRECTORY, LIBOMP_SHORT_OS, LIBOMP_STATS`.
- Primary command families used: `add_custom_command`.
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
