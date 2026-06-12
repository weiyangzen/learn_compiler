# Research: sources/meson/test cases/cmake/3 advanced no dep/subprojects/cmMod/CMakeLists.txt

## Purpose
CMake fixture file for `sources/meson/test cases/cmake/3 advanced no dep/subprojects/cmMod` used to exercise Meson CMake-subproject translation or module discovery.

Source size: 845 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/3 advanced no dep/subprojects/cmMod`.

## Important APIs/Data Structures
- `set()` sets CMake variables/options.
- `add_library()` declares CMake library targets.
- `add_executable()` declares CMake executable targets.
- `target_link_libraries()` wires target link dependencies.
- `cmake_minimum_required()` sets the required CMake version.
- `project()` declares the CMake project under test.
- `include_directories()` contributes to the CMake configure graph.
- `configure_file()` contributes to the CMake configure graph.
- `include()` loads CMake modules.
- `generate_export_header()` generates export headers.
- `set_target_properties()` contributes to the CMake configure graph.
- `target_compile_definitions()` sets compile definitions.
- `install()` declares install rules.

## Control Flow
- CMake version is established before project configuration.
- The CMake project declares its languages and global settings.
- CMake targets are declared, then Meson imports them as dependencies or build artifacts.

## Dependencies
- CMake GenerateExportHeader module.
- CMake source/build directory variables.

## Integration Points
- Consumed by the Meson fixture in `sources/meson/test cases/cmake/3 advanced no dep/subprojects/cmMod` or its parent test directory.
- Exports targets/dependencies that Meson should translate faithfully.

## Risks
- Include directory visibility/order must match CMake semantics.
- CMake cache/options must map correctly from Meson subproject_options().

## Test/Build Signals
- The parent Meson CMake project test passes only if this CMake configure graph imports and builds successfully.
