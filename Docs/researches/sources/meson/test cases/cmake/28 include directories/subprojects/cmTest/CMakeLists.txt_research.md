# Research: sources/meson/test cases/cmake/28 include directories/subprojects/cmTest/CMakeLists.txt

## Purpose
CMake fixture file for `sources/meson/test cases/cmake/28 include directories/subprojects/cmTest` used to exercise Meson CMake-subproject translation or module discovery.

Source size: 152 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/28 include directories/subprojects/cmTest`.

## Important APIs/Data Structures
- `cmake_minimum_required()` sets the required CMake version.
- `project()` declares the CMake project under test.
- `add_library()` declares CMake library targets.
- `target_include_directories()` exports or consumes include directories.

## Control Flow
- CMake version is established before project configuration.
- The CMake project declares its languages and global settings.
- CMake targets are declared, then Meson imports them as dependencies or build artifacts.

## Dependencies
- CMake interpreter, local fixture sources, and Meson cmake.subproject integration.

## Integration Points
- Consumed by the Meson fixture in `sources/meson/test cases/cmake/28 include directories/subprojects/cmTest` or its parent test directory.
- Exports targets/dependencies that Meson should translate faithfully.

## Risks
- Include directory visibility/order must match CMake semantics.

## Test/Build Signals
- The parent Meson CMake project test passes only if this CMake configure graph imports and builds successfully.
