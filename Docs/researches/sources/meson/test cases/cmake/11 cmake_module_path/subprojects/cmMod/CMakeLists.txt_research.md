# Research: sources/meson/test cases/cmake/11 cmake_module_path/subprojects/cmMod/CMakeLists.txt

## Purpose
CMake fixture file for `sources/meson/test cases/cmake/11 cmake_module_path/subprojects/cmMod` used to exercise Meson CMake-subproject translation or module discovery.

Source size: 436 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/11 cmake_module_path/subprojects/cmMod`.

## Important APIs/Data Structures
- `cmake_minimum_required()` sets the required CMake version.
- `project()` declares the CMake project under test.
- `message()` contributes to the CMake configure graph.
- `find_package()` tests package discovery.
- `add_custom_command()` creates generated files or command outputs.
- `add_executable()` declares CMake executable targets.

## Control Flow
- CMake version is established before project configuration.
- The CMake project declares its languages and global settings.
- Custom commands/targets generate files or command dependencies consumed by later targets.
- CMake targets are declared, then Meson imports them as dependencies or build artifacts.
- Package lookup runs through CMAKE_MODULE_PATH/prefix/toolchain behavior under test.

## Dependencies
- CMake package/module search paths and package config files.
- CMake source/build directory variables.

## Integration Points
- Consumed by the Meson fixture in `sources/meson/test cases/cmake/11 cmake_module_path/subprojects/cmMod` or its parent test directory.
- Exports targets/dependencies that Meson should translate faithfully.

## Risks
- Custom command output ordering and path translation are the main fragility.

## Test/Build Signals
- The parent Meson CMake project test passes only if this CMake configure graph imports and builds successfully.
