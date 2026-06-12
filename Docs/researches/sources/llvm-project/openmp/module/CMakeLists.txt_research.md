# Research: sources/llvm-project/openmp/module/CMakeLists.txt

## Purpose
This CMake file configures generation, optional compilation, and installation of OpenMP Fortran module artifacts (`omp_lib.mod`, `omp_lib_kinds.mod`, and `omp_lib.h`).

## Important APIs/Data Structures
- Key CMake functions/macros/targets referenced: `LIBOMP_FFLAGS, BUILD_FORTRAN_MODULES, LIBOMP_FORTRAN_SOURCE_FILE, _libomp_flang_intrinsic_mod_deps, _flang_intrinsic_mod_dir, ADDITIONAL_Fortran_FLAGS, destination, libomp-mod, omp_lib.F90.var, omp_lib.h.var`.
- Important configuration variables include: `LIBOMP_CONFIGURED_FFLAGS, LIBOMP_FFLAGS, LIBOMP_FORTRAN_MODULES, LIBOMP_FORTRAN_MODULES_COMPILER, LIBOMP_FORTRAN_SOURCE_FILE, LIBOMP_HAVE_M32_FORTRAN_FLAG, LIBOMP_HEADERS_INSTALL_PATH, LIBOMP_MODULES_INSTALL_PATH`.
- Primary command families used: `add_custom_command, add_custom_target, configure_file, install`.
- Included helper modules: `LibompCheckFortranFlag`.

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
