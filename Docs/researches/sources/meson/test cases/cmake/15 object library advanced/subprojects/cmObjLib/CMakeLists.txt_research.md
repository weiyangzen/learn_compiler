# Research: sources/meson/test cases/cmake/15 object library advanced/subprojects/cmObjLib/CMakeLists.txt

## Purpose
CMake fixture file for `sources/meson/test cases/cmake/15 object library advanced/subprojects/cmObjLib` used to exercise Meson CMake-subproject translation or module discovery.

Source size: 614 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/15 object library advanced/subprojects/cmObjLib`.

## Important APIs/Data Structures
- `add_library()` declares CMake library targets.
- `cmake_minimum_required()` sets the required CMake version.
- `project()` declares the CMake project under test.
- `add_executable()` declares CMake executable targets.
- `add_custom_command()` creates generated files or command outputs.
- `include_directories()` contributes to the CMake configure graph.
- `target_compile_definitions()` sets compile definitions.

## Control Flow
- CMake version is established before project configuration.
- The CMake project declares its languages and global settings.
- Custom commands/targets generate files or command dependencies consumed by later targets.
- CMake targets are declared, then Meson imports them as dependencies or build artifacts.

## Dependencies
- CMake source/build directory variables.

## Integration Points
- Consumed by the Meson fixture in `sources/meson/test cases/cmake/15 object library advanced/subprojects/cmObjLib` or its parent test directory.
- Exports targets/dependencies that Meson should translate faithfully.

## Risks
- Custom command output ordering and path translation are the main fragility.
- Include directory visibility/order must match CMake semantics.

## Test/Build Signals
- The parent Meson CMake project test passes only if this CMake configure graph imports and builds successfully.
