# Research: sources/meson/test cases/cmake/27 dependency fallback/subprojects/force_cmake/CMakeLists.txt

## Purpose
CMake fixture file for `sources/meson/test cases/cmake/27 dependency fallback/subprojects/force_cmake` used to exercise Meson CMake-subproject translation or module discovery.

Source size: 68 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/27 dependency fallback/subprojects/force_cmake`.

## Important APIs/Data Structures
- `cmake_minimum_required()` sets the required CMake version.
- `project()` declares the CMake project under test.

## Control Flow
- CMake version is established before project configuration.
- The CMake project declares its languages and global settings.

## Dependencies
- CMake interpreter, local fixture sources, and Meson cmake.subproject integration.

## Integration Points
- Consumed by the Meson fixture in `sources/meson/test cases/cmake/27 dependency fallback/subprojects/force_cmake` or its parent test directory.
- Exports targets/dependencies that Meson should translate faithfully.

## Risks
- CMake-to-Meson translation changes can break this fixture even though native CMake behavior remains valid.

## Test/Build Signals
- The parent Meson CMake project test passes only if this CMake configure graph imports and builds successfully.
