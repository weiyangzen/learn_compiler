# Research: sources/llvm-project/openmp/libompd/src/CMakeLists.txt

## Purpose

This build file defines the `ompd` shared library target for the LLVM OpenMP OMPD implementation. It selects the implementation sources, registers an OpenMP metadata dependency, arranges dependency ordering with `libomp`, configures C++ standard and optional standard-library flags, sets include paths, and installs the resulting library.

## Important APIs/Data Structures

- CMake project: `project(libompd)` with `cmake_minimum_required(VERSION 3.20.0)`.
- Target: `add_library(ompd SHARED TargetValue.cpp omp-debug.cpp omp-state.cpp omp-icv.cpp)`.
- Dependency declarations: `openmp_register_meta_dep(ompd)` and `add_dependencies(ompd omp)`.
- Configuration option: `LIBOMPD_LD_STD_FLAGS` toggles `libstdc++` flag insertion/replacement.
- Include directories: current source dir, `${LIBOMP_INCLUDE_DIR}`, and `${LIBOMP_SRC_DIR}`.
- Install rule places library/archive/runtime artifacts under OpenMP install locations.

## Control Flow

CMake first creates the shared library from the listed OMPD sources. It then registers the target as an OpenMP meta dependency and adds an ordering dependency on `omp`; comments clarify that this is not a code-link dependency but ensures generated import libraries exist first. The file appends `-std=c++11` to C++ flags. If `LIBOMPD_LD_STD_FLAGS` is true, it rewrites or prepends standard-library flags in compile and shared-linker settings. Finally, it configures include directories and install destinations.

## Dependencies

- Listed local sources `TargetValue.cpp` and `omp-debug.cpp`, plus unlisted sibling sources `omp-state.cpp` and `omp-icv.cpp` that are part of the actual target.
- OpenMP CMake infrastructure for `openmp_register_meta_dep`.
- Variables from the enclosing OpenMP build: `LIBOMP_INCLUDE_DIR`, `LIBOMP_SRC_DIR`, `OPENMP_INSTALL_LIBDIR`, and `CMAKE_INSTALL_BINDIR`.
- `omp` target for build ordering.

## Integration Points

This file builds the OMPD library that the GDB plugin discovers through `ompd_dll_locations` and loads with `ompdModule.ompd_open`. `TargetValue.cpp` supplies target-memory access helpers, and `omp-debug.cpp` supplies many exported OMPD APIs. The include paths connect the implementation to `omp-tools.h`, `ompd-private.h`, and runtime internals.

## Risks

- It mutates global `CMAKE_CXX_FLAGS` and `CMAKE_SHARED_LINKER_FLAGS`, which can have broader effects than target-local properties.
- The standard-library option description says "Use -stdlibc++ instead of -libc++", while the code uses `-stdlib=libstdc++`; wording and flag spelling should stay aligned.
- Adding `-std=c++11` globally can conflict with a toolchain or parent project that already sets a newer standard differently.
- The target depends on runtime internal headers and generated import library ordering, so standalone builds outside the LLVM OpenMP tree are fragile.

## Test/Build Signals

Primary build signals are successful creation of the shared `ompd` library and successful install under the OpenMP library directory. Runtime confirmation comes from the GDB plugin loading the produced library and `ompd_get_api_version` returning the expected version.
