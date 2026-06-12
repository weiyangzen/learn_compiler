# Research: sources/llvm-project/openmp/tools/archer/CMakeLists.txt

## Purpose

build the Archer OMPT ThreadSanitizer tool when OMPT and Archer support are enabled.

## Important APIs and Data Structures

`LIBOMP_ARCHER_SUPPORT`, shared/static `archer` targets from `ompt-tsan.cpp`, optional libc++ dependencies, installation, meta dependency registration, and test subdirectory inclusion.

## Control Flow

When enabled, CMake adds include paths, builds shared and static Archer libraries, wires optional C++ runtime dependencies, installs the libraries, and enables tests.

## Dependencies

CMake commands/functions: `set`, `if`, `include_directories`, `add_library`, `target_link_libraries`, `add_library`, `if`, `add_dependencies`, `add_dependencies`, `endif`, `if`, `add_dependencies`.

## Integration Points

This integrates with the OpenMP/LLVM CMake build graph and lit test registration.

## Risks

CMake variable scope and optional target existence are the main risks; this file must remain compatible with both in-tree LLVM project builds and runtimes builds where some dependencies are absent.

## Test and Build Signals

Build signal is successful compilation of this source in its parent test/build context.
