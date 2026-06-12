# Research: sources/meson/test cases/cmake/19 advanced options/subprojects/cmOpts/CMakeLists.txt

## Purpose
CMake fixture file for `sources/meson/test cases/cmake/19 advanced options/subprojects/cmOpts` used to exercise Meson CMake-subproject translation or module discovery.

Source size: 465 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/19 advanced options/subprojects/cmOpts`.

## Important APIs/Data Structures
- `set()` sets CMake variables/options.
- `add_library()` declares CMake library targets.
- `cmake_minimum_required()` sets the required CMake version.
- `project()` declares the CMake project under test.
- `if()` contributes to the CMake configure graph.
- `message()` contributes to the CMake configure graph.
- `endif()` contributes to the CMake configure graph.
- `add_executable()` declares CMake executable targets.
- `target_link_libraries()` wires target link dependencies.
- `install()` declares install rules.

## Control Flow
- CMake version is established before project configuration.
- The CMake project declares its languages and global settings.
- CMake targets are declared, then Meson imports them as dependencies or build artifacts.

## Dependencies
- CMake interpreter, local fixture sources, and Meson cmake.subproject integration.

## Integration Points
- Consumed by the Meson fixture in `sources/meson/test cases/cmake/19 advanced options/subprojects/cmOpts` or its parent test directory.
- Exports targets/dependencies that Meson should translate faithfully.

## Risks
- CMake cache/options must map correctly from Meson subproject_options().

## Test/Build Signals
- The parent Meson CMake project test passes only if this CMake configure graph imports and builds successfully.
