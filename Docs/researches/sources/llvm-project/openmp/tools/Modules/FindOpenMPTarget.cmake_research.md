# Research: sources/llvm-project/openmp/tools/Modules/FindOpenMPTarget.cmake

## Purpose

find compiler and runtime flags needed to build OpenMP target offload code for requested devices.

## Important APIs and Data Structures

`_OPENMP_TARGET_DEVICE_FLAG_CANDIDATES()`, `_OPENMP_TARGET_DEVICE_CANDIDATES()`, `_OPENMP_TARGET_DEVICE_ARCH_CANDIDATES()`, `_OPENMP_TARGET_DEVICE_GET_FLAGS()`, `try_compile()`, and `find_package_handle_standard_args()`. Declared functions/classes/tests include `_OPENMP_TARGET_DEVICE_FLAG_CANDIDATES`, `_OPENMP_TARGET_DEVICE_CANDIDATES`, `_OPENMP_TARGET_DEVICE_ARCH_CANDIDATES`, `main`, `_OPENMP_TARGET_WRITE_SOURCE_FILE`, `_OPENMP_TARGET_DEVICE_GET_FLAGS`. OpenMP pragmas include `omp target map(from: isHost)`.

## Control Flow

The module finds host OpenMP first, constructs candidate device/triple/arch flag combinations, writes a target test source, tries compilation for each component, caches discovered flags/libs/devices/arches, and reports `OpenMPTarget_FOUND`.

## Dependencies

CMake commands/functions: `cmake_policy`, `cmake_policy`, `find_package`, `function`, `if`, `unset`, `set`, `set`, `set`, `set`, `set`, `if`.

## Integration Points

This integrates with the OpenMP/LLVM CMake build graph and lit test registration.

## Risks

CMake variable scope and optional target existence are the main risks; this file must remain compatible with both in-tree LLVM project builds and runtimes builds where some dependencies are absent.

## Test and Build Signals

Build signal is successful compilation of this source in its parent test/build context.
