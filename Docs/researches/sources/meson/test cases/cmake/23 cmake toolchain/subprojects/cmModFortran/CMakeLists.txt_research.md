# Research: sources/meson/test cases/cmake/23 cmake toolchain/subprojects/cmModFortran/CMakeLists.txt

## Purpose
CMake fixture file for `sources/meson/test cases/cmake/23 cmake toolchain/subprojects/cmModFortran` used to exercise Meson CMake-subproject translation or module discovery.

Source size: 564 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/23 cmake toolchain/subprojects/cmModFortran`.

## Important APIs/Data Structures
- `if()` contributes to the CMake configure graph.
- `message()` contributes to the CMake configure graph.
- `endif()` contributes to the CMake configure graph.
- `cmake_minimum_required()` sets the required CMake version.
- `project()` declares the CMake project under test.

## Control Flow
- CMake version is established before project configuration.
- The CMake project declares its languages and global settings.

## Dependencies
- Fortran compiler/toolchain support.

## Integration Points
- Consumed by the Meson fixture in `sources/meson/test cases/cmake/23 cmake toolchain/subprojects/cmModFortran` or its parent test directory.
- Exports targets/dependencies that Meson should translate faithfully.

## Risks
- CMake-to-Meson translation changes can break this fixture even though native CMake behavior remains valid.

## Test/Build Signals
- The parent Meson CMake project test passes only if this CMake configure graph imports and builds successfully.
