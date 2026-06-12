# Research: sources/meson/test cases/linuxlike/13 cmake dependency/cmake/FindImportedTarget.cmake

## Purpose
Provides a CMake package/config fixture for `13 cmake dependency`, allowing Meson to exercise CMake dependency discovery and imported target translation.

## Important APIs/Data Structures
CMake command(s): `find_package`, `if`, `set`, `add_library`, `set_property`, `set_target_properties`, `else`, `endif`. Package lookup(s): `ZLIB`. Imported/alias target(s): `mesonTestLibDefs`, `MesonTest::TestLibDefs`. Referenced variable(s): `ZLIB_LIBRARY`, `ZLIB_INCLUDE_DIR`.

## Control Flow
Meson's CMake dependency backend loads this file while resolving a dependency, runs the CMake commands to discover packages or define imported targets, and translates target properties back into Meson compile/link arguments.

## Dependencies
Depends on CMake, any package lookup(s) `ZLIB`, and variables or files arranged by the linuxlike test fixture.

## Integration Points
Integrated by the linuxlike CMake dependency Meson case; companion C sources verify that translated include directories, compile definitions, and link libraries reach a real target.

## Risks
Generator expressions, imported target visibility, and config-version semantics are easy to mis-translate. Optional package discovery can also make the case skip or fail differently across hosts.

## Test/Build Signals
Strong signals are Meson finding the CMake dependency, creating the expected imported target mapping, compiling with required definitions, and linking the companion executable.
