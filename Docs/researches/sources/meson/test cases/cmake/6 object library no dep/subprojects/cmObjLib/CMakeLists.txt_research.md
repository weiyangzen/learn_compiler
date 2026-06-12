# Research: sources/meson/test cases/cmake/6 object library no dep/subprojects/cmObjLib/CMakeLists.txt

## Purpose
CMake fixture file for `sources/meson/test cases/cmake/6 object library no dep/subprojects/cmObjLib` used to exercise Meson CMake-subproject translation or module discovery.

Source size: 213 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/6 object library no dep/subprojects/cmObjLib`.

## Important APIs/Data Structures
- `add_library()` declares CMake library targets.
- `cmake_minimum_required()` sets the required CMake version.
- `project()` declares the CMake project under test.

## Control Flow
- CMake version is established before project configuration.
- The CMake project declares its languages and global settings.
- CMake targets are declared, then Meson imports them as dependencies or build artifacts.

## Dependencies
- CMake interpreter, local fixture sources, and Meson cmake.subproject integration.

## Integration Points
- Consumed by the Meson fixture in `sources/meson/test cases/cmake/6 object library no dep/subprojects/cmObjLib` or its parent test directory.
- Exports targets/dependencies that Meson should translate faithfully.

## Risks
- CMake-to-Meson translation changes can break this fixture even though native CMake behavior remains valid.

## Test/Build Signals
- The parent Meson CMake project test passes only if this CMake configure graph imports and builds successfully.
