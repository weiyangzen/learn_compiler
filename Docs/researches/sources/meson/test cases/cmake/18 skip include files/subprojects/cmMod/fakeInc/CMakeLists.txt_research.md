# Research: sources/meson/test cases/cmake/18 skip include files/subprojects/cmMod/fakeInc/CMakeLists.txt

## Purpose
CMake fixture file for `sources/meson/test cases/cmake/18 skip include files/subprojects/cmMod/fakeInc` used to exercise Meson CMake-subproject translation or module discovery.

Source size: 538 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/18 skip include files/subprojects/cmMod/fakeInc`.

## Important APIs/Data Structures
- `list()` contributes to the CMake configure graph.
- `set()` sets CMake variables/options.
- `set_property()` contributes to the CMake configure graph.
- `set_source_files_properties()` contributes to the CMake configure graph.
- `include_directories()` contributes to the CMake configure graph.
- `add_library()` declares CMake library targets.
- `include()` loads CMake modules.
- `generate_export_header()` generates export headers.

## Control Flow
- CMake targets are declared, then Meson imports them as dependencies or build artifacts.

## Dependencies
- CMake GenerateExportHeader module.
- CMake source/build directory variables.

## Integration Points
- Consumed by the Meson fixture in `sources/meson/test cases/cmake/18 skip include files/subprojects/cmMod/fakeInc` or its parent test directory.
- Exports targets/dependencies that Meson should translate faithfully.

## Risks
- Include directory visibility/order must match CMake semantics.
- CMake cache/options must map correctly from Meson subproject_options().

## Test/Build Signals
- The parent Meson CMake project test passes only if this CMake configure graph imports and builds successfully.
