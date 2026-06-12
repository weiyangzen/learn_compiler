# Research: sources/meson/test cases/fortran/15 include/subprojects/cmake_inc/CMakeLists.txt

## Purpose
Provides a CMake package/config fixture for `15 include`, allowing Meson to exercise CMake dependency discovery and imported target translation.

## Important APIs/Data Structures
CMake command(s): `cmake_minimum_required`, `project`, `add_executable`. Package lookup(s): none visible. Imported/alias target(s): none visible. Referenced variable(s): none visible.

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
