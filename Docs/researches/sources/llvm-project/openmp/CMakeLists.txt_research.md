# Research: sources/llvm-project/openmp/CMakeLists.txt

## Purpose
This top-level OpenMP CMake file configures the LLVM OpenMP runtime build within the LLVM runtimes/projects flow. It rejects removed standalone mode, sets install paths, selects test compilers, configures libomp/libomptarget options, and adds runtime subdirectories.

## Important APIs/Data Structures
Key variables include `OPENMP_INSTALL_LIBDIR`, `OPENMP_TEST_*_COMPILER`, `LIBOMP_VERSION_*`, `LIBOMP_HEADERS_INSTALL_PATH`, `OPENMP_ENABLE_LIBOMPTARGET`, and `OPENMP_ENABLE_OMPT_TOOLS`. It defines meta-targets `openmp`, `install-openmp`, and `install-openmp-stripped`.

## Control Flow
The file sets module paths, validates build mode, chooses target-specific install layout, detects default test compilers, configures C++17, includes OpenMP CMake helper modules, computes libomp version information, and decides whether to build the GPU `device` runtime or the host `module`, `runtime`, `tools`, `libompd`, and `docs` subtrees. It ends by constructing `check-openmp`.

## Dependencies
It depends on LLVM common CMake utilities, `GNUInstallDirs`, `config-ix`, `HandleOpenMPOptions`, `LibompUtils`, `LibompHandleFlags`, `OpenMPTesting`, and optional Clang resource-dir helpers.

## Integration Points
Subdirectories register their build products through `openmp_register_meta_dep`. Test infrastructure is accumulated globally and finalized by `construct_check_openmp_target`.

## Risks
Build behavior is highly conditional on LLVM runtimes variables, target triples, compiler targets, and platform. Mis-set `LLVM_DEFAULT_TARGET_TRIPLE` can switch the build into the device-only path.

## Test/Build Signals
Successful configuration creates `openmp`, install targets, and `check-openmp`. Failure in legacy standalone mode is deliberate and instructive.
