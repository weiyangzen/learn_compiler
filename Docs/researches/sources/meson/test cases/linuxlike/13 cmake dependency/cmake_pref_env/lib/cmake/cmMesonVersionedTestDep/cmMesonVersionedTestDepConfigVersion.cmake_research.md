# Research: sources/meson/test cases/linuxlike/13 cmake dependency/cmake_pref_env/lib/cmake/cmMesonVersionedTestDep/cmMesonVersionedTestDepConfigVersion.cmake

## Purpose
Provides a CMake package/config fixture for `13 cmake dependency`, allowing Meson to exercise CMake dependency discovery and imported target translation.

## Important APIs/Data Structures
CMake command(s): `set`, `if`, `endif`, `else`. Package lookup(s): none visible. Imported/alias target(s): none visible. Referenced variable(s): `PACKAGE_FIND_VERSION_MAJOR`, `PACKAGE_FIND_VERSION`.

## Control Flow
Meson's CMake dependency backend loads this file while resolving a dependency, runs the CMake commands to discover packages or define imported targets, and translates target properties back into Meson compile/link arguments.

## Dependencies
Depends on CMake, any package lookup(s) none visible, and variables or files arranged by the linuxlike test fixture.

## Integration Points
Integrated by the linuxlike CMake dependency Meson case; companion C sources verify that translated include directories, compile definitions, and link libraries reach a real target.

## Risks
Generator expressions, imported target visibility, and config-version semantics are easy to mis-translate. Optional package discovery can also make the case skip or fail differently across hosts.

## Test/Build Signals
Strong signals are Meson finding the CMake dependency, creating the expected imported target mapping, compiling with required definitions, and linking the companion executable.
