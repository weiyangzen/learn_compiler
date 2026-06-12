# Research: sources/meson/test cases/cmake/22 cmake module/cmake_project/CMakeLists.txt

## Purpose
CMake fixture file for `sources/meson/test cases/cmake/22 cmake module/cmake_project` used to exercise Meson CMake-subproject translation or module discovery.

Source size: 93 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/22 cmake module/cmake_project`.

## Important APIs/Data Structures
- `cmake_minimum_required()` sets the required CMake version.
- `project()` declares the CMake project under test.
- `find_package()` tests package discovery.

## Control Flow
- CMake version is established before project configuration.
- The CMake project declares its languages and global settings.
- Package lookup runs through CMAKE_MODULE_PATH/prefix/toolchain behavior under test.

## Dependencies
- CMake package/module search paths and package config files.

## Integration Points
- Consumed by the Meson fixture in `sources/meson/test cases/cmake/22 cmake module/cmake_project` or its parent test directory.
- Exports targets/dependencies that Meson should translate faithfully.

## Risks
- CMake-to-Meson translation changes can break this fixture even though native CMake behavior remains valid.

## Test/Build Signals
- The parent Meson CMake project test passes only if this CMake configure graph imports and builds successfully.
