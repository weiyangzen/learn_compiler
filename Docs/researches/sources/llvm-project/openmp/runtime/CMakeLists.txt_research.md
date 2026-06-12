# Research: sources/llvm-project/openmp/runtime/CMakeLists.txt

## Purpose
This CMake file is the top-level libomp runtime configuration entry, selecting architecture, feature flags, library type, OMPT/OMPD support, and runtime subdirectories.

## Important APIs/Data Structures
- Key CMake functions/macros/targets referenced: `CMAKE_MODULE_PATH, LIBOMP_ARCH, LIBOMP_ENABLE_ASSERTIONS, LIBOMP_PROFILING_SUPPORT, LIBOMP_ARCH_AARCH64_A64FX, LIBOMP_LIB_TYPE, LIBOMP_MIC_ARCH, LIBOMP_OSX_ARCHITECTURES, CMAKE_OSX_ARCHITECTURES, CMAKE_MACOSX_RPATH, LIBOMP_LINKER_LANGUAGE, CMAKE_CXX_IMPLICIT_LINK_LIBRARIES`.
- Important configuration variables include: `LIBOMP_ARCH, LIBOMP_ARCH_AARCH64_A64FX, LIBOMP_ASMFLAGS, LIBOMP_BASE_DIR, LIBOMP_BINARY_DIR, LIBOMP_COPY_EXPORTS, LIBOMP_CPPFLAGS, LIBOMP_CXXFLAGS, LIBOMP_DEFAULT_LIB_NAME, LIBOMP_DETECT_AARCH64_A64FX, LIBOMP_DL_LIBS, LIBOMP_ENABLE_ARM64X, LIBOMP_ENABLE_ASSERTIONS, LIBOMP_ENABLE_SHARED, LIBOMP_HAVE_ADAPTIVE_LOCKS, LIBOMP_HAVE_HWLOC, LIBOMP_HAVE_OMPT_SUPPORT, LIBOMP_HAVE_QUAD_PRECISION`.
- Primary command families used: `set/include logic`.
- Included helper modules: `LibompDefinitions, LibompGetArchitecture, arm64x, config-ix`.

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
