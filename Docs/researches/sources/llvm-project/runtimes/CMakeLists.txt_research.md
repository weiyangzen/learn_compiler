# Research: sources/llvm-project/runtimes/CMakeLists.txt

## Purpose

`runtimes/CMakeLists.txt` is the top-level CMake coordinator for building LLVM runtime subprojects either as part of a bootstrapping LLVM build or as a standalone runtimes build.

## Important APIs and Data Structures

Important variables include `LLVM_ENABLE_RUNTIMES`, `LLVM_DEFAULT_RUNTIMES`, `LLVM_SUPPORTED_RUNTIMES`, `LLVM_TREE_AVAILABLE`, `LLVM_LIBRARY_OUTPUT_INTDIR`, `LLVM_RUNTIME_OUTPUT_INTDIR`, `LLVM_DEFAULT_TARGET_TRIPLE`, `LLVM_TARGET_TRIPLE`, `RUNTIMES_OUTPUT_RESOURCE_DIR`, `RUNTIMES_INSTALL_RESOURCE_PATH`, `LLVM_INCLUDE_TESTS`, and `LLVM_RUNTIMES_LIT_DEPENDS`. Local functions/macros include `runtime_register_component()`, `filter_prefixed()`, and `build_gtest()`.

## Control Flow

Configuration detects bootstrap versus standalone mode, resolves enabled runtime directories, finds LLVM/Clang packages if available, normalizes compiler include/link-check behavior, computes output/install resource paths, optionally includes Fortran configuration, registers lit testing, sets `HAVE_<RUNTIME>` variables, adds each runtime subdirectory, finalizes test targets, emits component metadata, and optionally merges compile commands.

## Dependencies

It depends on LLVM common CMake modules, `find_package(LLVM)`, `find_package(Clang)`, Python 3, toolchain helper modules, lit helper macros, and runtime subprojects such as libc, libcxx, compiler-rt, openmp, flang-rt, and others.

## Integration Points

This file is the central integration point between the LLVM monorepo build, standalone runtime configuration, runtime install layout, lit test discovery, and generated compiler resource directories.

## Risks

Runtime ordering matters because some projects depend on others. Compiler flag probes can be fragile under sanitizers, cross-compilation, nvptx, or missing unwinder/libc++ environments. Standalone builds must synthesize enough LLVM paths for tests and install layout to work.

## Test and Build Signals

Signals include successful CMake configuration with selected `LLVM_ENABLE_RUNTIMES`, correct `check-runtimes`/`runtimes-test-depends` targets, generated `lit.tests`, valid resource directories, and merged compile commands when requested.
