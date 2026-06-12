# Research: sources/meson/test cases/cmake/10 header only/subprojects/cmMod/CMakeLists.txt

## Purpose
CMake fixture file for `sources/meson/test cases/cmake/10 header only/subprojects/cmMod` used to exercise Meson CMake-subproject translation or module discovery.

Source size: 540 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/10 header only/subprojects/cmMod`.

## Important APIs/Data Structures
- `target_compile_definitions()` sets compile definitions.
- `cmake_minimum_required()` sets the required CMake version.
- `project()` declares the CMake project under test.
- `set()` sets CMake variables/options.
- `add_definitions()` contributes to the CMake configure graph.
- `add_library()` declares CMake library targets.
- `set_target_properties()` contributes to the CMake configure graph.
- `target_include_directories()` exports or consumes include directories.

## Control Flow
- CMake version is established before project configuration.
- The CMake project declares its languages and global settings.
- CMake targets are declared, then Meson imports them as dependencies or build artifacts.

## Dependencies
- CMake source/build directory variables.

## Integration Points
- Consumed by the Meson fixture in `sources/meson/test cases/cmake/10 header only/subprojects/cmMod` or its parent test directory.
- Exports targets/dependencies that Meson should translate faithfully.

## Risks
- Include directory visibility/order must match CMake semantics.

## Test/Build Signals
- The parent Meson CMake project test passes only if this CMake configure graph imports and builds successfully.
