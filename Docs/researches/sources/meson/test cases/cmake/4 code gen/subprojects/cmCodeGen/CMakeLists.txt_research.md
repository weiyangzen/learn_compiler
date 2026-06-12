# Research: sources/meson/test cases/cmake/4 code gen/subprojects/cmCodeGen/CMakeLists.txt

## Purpose
CMake fixture file for `sources/meson/test cases/cmake/4 code gen/subprojects/cmCodeGen` used to exercise Meson CMake-subproject translation or module discovery.

Source size: 114 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/4 code gen/subprojects/cmCodeGen`.

## Important APIs/Data Structures
- `cmake_minimum_required()` sets the required CMake version.
- `project()` declares the CMake project under test.
- `set()` sets CMake variables/options.
- `add_executable()` declares CMake executable targets.

## Control Flow
- CMake version is established before project configuration.
- The CMake project declares its languages and global settings.
- CMake targets are declared, then Meson imports them as dependencies or build artifacts.

## Dependencies
- CMake interpreter, local fixture sources, and Meson cmake.subproject integration.

## Integration Points
- Consumed by the Meson fixture in `sources/meson/test cases/cmake/4 code gen/subprojects/cmCodeGen` or its parent test directory.
- Exports targets/dependencies that Meson should translate faithfully.

## Risks
- CMake cache/options must map correctly from Meson subproject_options().

## Test/Build Signals
- The parent Meson CMake project test passes only if this CMake configure graph imports and builds successfully.
