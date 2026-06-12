# Research: sources/meson/test cases/cmake/8 custom command/subprojects/cmMod/CMakeLists.txt

## Purpose
CMake fixture file for `sources/meson/test cases/cmake/8 custom command/subprojects/cmMod` used to exercise Meson CMake-subproject translation or module discovery.

Source size: 6197 bytes. Parent fixture/directory: `sources/meson/test cases/cmake/8 custom command/subprojects/cmMod`.

## Important APIs/Data Structures
- `add_custom_command()` creates generated files or command outputs.
- `set()` sets CMake variables/options.
- `add_executable()` declares CMake executable targets.
- `add_custom_target()` creates phony command targets.
- `list()` contributes to the CMake configure graph.
- `add_dependencies()` contributes to the CMake configure graph.
- `include_directories()` contributes to the CMake configure graph.
- `cmake_minimum_required()` sets the required CMake version.
- `project()` declares the CMake project under test.
- `add_definitions()` contributes to the CMake configure graph.
- `add_subdirectory()` integrates nested CMake projects.
- `add_library()` declares CMake library targets.
- `include()` loads CMake modules.
- `generate_export_header()` generates export headers.

## Control Flow
- CMake version is established before project configuration.
- The CMake project declares its languages and global settings.
- Custom commands/targets generate files or command dependencies consumed by later targets.
- Nested CMake directories are configured as part of the fixture graph.
- CMake targets are declared, then Meson imports them as dependencies or build artifacts.

## Dependencies
- CMake GenerateExportHeader module.
- CMake source/build directory variables.

## Integration Points
- Consumed by the Meson fixture in `sources/meson/test cases/cmake/8 custom command/subprojects/cmMod` or its parent test directory.
- Exports targets/dependencies that Meson should translate faithfully.

## Risks
- Custom command output ordering and path translation are the main fragility.
- Include directory visibility/order must match CMake semantics.
- CMake cache/options must map correctly from Meson subproject_options().

## Test/Build Signals
- The parent Meson CMake project test passes only if this CMake configure graph imports and builds successfully.
