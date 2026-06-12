# Research: sources/llvm-project/openmp/runtime/cmake/arm64x.cmake

## Purpose
This CMake file provides helper logic for Windows ARM64X/ARM64EC combined library handling.

## Important APIs/Data Structures
- Key CMake functions/macros/targets referenced: `set_arm64ec_dll_dependencies, set_arm64ec_lib_dependencies, handle_arm64ec_target, handle_arm64x, arm64ReproDir, CMAKE_SKIP_INSTALL_RULES, REPRO_FILE, non_def, targets, target}.def, target`.
- Important configuration variables include: `LIBOMP_ARCH, LIBOMP_HAVE_LINKREPROFULLPATHRSP_FLAG`.
- Primary command families used: `add_custom_target, check_linker_flag, install`.
- Included helper modules: `CheckLinkerFlag`.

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
