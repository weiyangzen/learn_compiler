# Research: sources/meson/test cases/frameworks/30 scalapack/cmake/FindSCALAPACK.cmake

## Purpose
Provides a CMake package/config fixture for `30 scalapack`, allowing Meson to exercise CMake dependency discovery and imported target translation.

## Important APIs/Data Structures
CMake command(s): `function`, `set`, `foreach`, `find_library`, `if`, `message`, `return`, `endif`, `list`, `endforeach`, `find_path`, `endfunction`, and 10 more. Package lookup(s): `PkgConfig`, `Threads`. Imported/alias target(s): none visible. Referenced variable(s): `ARGV`, `_mkl_libs`, `s`, `MKL_LIBRARY_DIRS`, `MKL_LIBDIR`, `_mkl_bitflag`, `MKL_INCLUDE_DIRS`, `SCALAPACK_LIB`, `SCALAPACK_INCLUDE_DIR`, `_mkltype`, `_impi`, `SCALAPACK_LIBRARY_DIRS`, and 2 more.

## Control Flow
Meson's CMake dependency backend loads this file while resolving a dependency, runs the CMake commands to discover packages or define imported targets, and translates target properties back into Meson compile/link arguments.

## Dependencies
Depends on CMake, any package lookup(s) `PkgConfig`, `Threads`, and variables or files arranged by the linuxlike test fixture.

## Integration Points
Integrated by the linuxlike CMake dependency Meson case; companion C sources verify that translated include directories, compile definitions, and link libraries reach a real target.

## Risks
Generator expressions, imported target visibility, and config-version semantics are easy to mis-translate. Optional package discovery can also make the case skip or fail differently across hosts.

## Test/Build Signals
Strong signals are Meson finding the CMake dependency, creating the expected imported target mapping, compiling with required definitions, and linking the companion executable.
