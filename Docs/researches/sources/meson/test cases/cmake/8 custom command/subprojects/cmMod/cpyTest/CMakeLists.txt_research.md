# Research: sources/meson/test cases/cmake/8 custom command/subprojects/cmMod/cpyTest/CMakeLists.txt

## Purpose
CMake fixture file for `sources/meson/test cases/cmake/8 custom command/subprojects/cmMod/cpyTest` used to exercise Meson CMake-subproject translation or module discovery.

Source size: 222 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/8 custom command/subprojects/cmMod/cpyTest`.

## Important APIs/Data Structures
- `add_custom_command()` creates generated files or command outputs.
- `add_custom_target()` creates phony command targets.

## Control Flow
- Custom commands/targets generate files or command dependencies consumed by later targets.

## Dependencies
- CMake source/build directory variables.

## Integration Points
- Consumed by the Meson fixture in `sources/meson/test cases/cmake/8 custom command/subprojects/cmMod/cpyTest` or its parent test directory.
- Exports targets/dependencies that Meson should translate faithfully.

## Risks
- Custom command output ordering and path translation are the main fragility.

## Test/Build Signals
- The parent Meson CMake project test passes only if this CMake configure graph imports and builds successfully.
