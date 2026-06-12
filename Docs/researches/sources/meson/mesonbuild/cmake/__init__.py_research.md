# Research: sources/meson/mesonbuild/cmake/__init__.py

## Purpose

`cmake/__init__.py` is the package-level export surface for Meson's CMake integration. It gathers common CMake interpreter, executor, trace, toolchain, and helper symbols into `mesonbuild.cmake`.

## Important APIs and Data Structures

- `__all__` exports `CMakeExecutor`, `CMakeExecScope`, `CMakeException`, `CMakeInterpreter`, `CMakeTarget`, `CMakeToolchain`, `CMakeTraceParser`, `TargetOptions`, `language_map`, `cmake_defines_to_args`, `check_cmake_args`, `cmake_is_debug`, and `resolve_cmake_trace_targets`.
- Re-exports come from `.common`, `.executor`, `.interpreter`, `.toolchain`, `.traceparser`, and `.tracetargets`.

## Control Flow

Importing `mesonbuild.cmake` imports the selected CMake submodules and binds their primary classes/functions in the package namespace. This file contains no CMake execution or trace parsing itself.

## Dependencies

The file depends on sibling CMake modules: `common`, `executor`, `interpreter`, `toolchain`, `traceparser`, and `tracetargets`. Those modules provide the actual CMake command handling and conversion logic.

## Integration Points

Meson code that needs CMake support can import from the package-level namespace instead of individual implementation modules. The `__all__` list documents the intended public package API and helps keep CMake integration imports consistent.

## Risks

API drift between this re-export list and implementation modules can break package imports. Because imports are eager, an error in any re-exported CMake module can make `mesonbuild.cmake` unusable even if a caller only needs one helper.

## Test and Build Signals

Import smoke tests should verify every `__all__` symbol resolves from `mesonbuild.cmake`. Broader CMake integration tests indirectly validate that these aliases continue to point at working executor, interpreter, toolchain, trace parser, and target-resolution implementations.
