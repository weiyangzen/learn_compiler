# Research: sources/meson/mesonbuild/dependencies/hdf5.py

## Purpose

`hdf5.py` implements HDF5 dependency detection using pkg-config and HDF5 compiler wrapper tools. It compensates for common HDF5 metadata problems, especially missing high-level libraries and incomplete include paths.

## Important APIs/Data Structures

- `HDF5PkgConfigDependency` extends `PkgConfigDependency` for C, C++, and Fortran HDF5 packages.
- `HDF5ConfigToolDependency` extends `ConfigToolDependency` around `h5cc`, `h5c++`, `h5fc`, and parallel variants.
- `_sanitize_version()` extracts the HDF5 version from `-showconfig` output.
- `hdf5_factory()` returns pkg-config candidates for known and discovered `hdf5*.pc` modules plus a config-tool fallback.

## Control Flow

The pkg-config path validates the requested language, runs normal pkg-config detection, then scans include arguments for `shared` or `static` subdirectories that some HDF5 packages omit. It rewrites link args by examining file paths and inserting matching high-level HDF5 libraries near the core library: C++ adds `_hl_cpp` and `_cpp`, Fortran adds `_hl_fortran`, `hl_fortran`, and `_fortran`, and all languages add the C high-level `_hl` library if present.

The config-tool path selects the correct tool names and environment variables for the requested language. Before invoking the wrapper, it temporarily sets `HDF5_CC`, `HDF5_CXX`, or `HDF5_FC` and corresponding linker variables to Meson's compiler and linker commands. It then parses `-show -c` for compile args and `-show -shlib` or `-show -noshlib` for link args, accepting include/define/compiler flags, pthread, `-L`, `-l`, `-Wl`, and direct file paths. If no linkable item is found, it rejects known broken CMake-generated wrapper output.

`hdf5_factory()` prioritizes `hdf5` and `hdf5-serial`, optionally augments the set with every pkg-config module beginning with `hdf5`, then appends the config-tool candidate.

## Dependencies

The module depends on Meson's pkg-config and config-tool backends, dependency candidates, `PkgConfigInterface.list_all()`, ordered sets, compiler command joining, environment mutation, and filesystem checks through `Path`.

## Integration Points

The factory is registered as `packages['hdf5']`. Consumers can request language-specific HDF5 dependencies and static/shared behavior through normal dependency kwargs. The resulting dependency contributes compile and link args to Meson targets and inherits version checks from the underlying backend.

## Risks

The config-tool constructor mutates process environment variables and must delete them in `finally`; interrupted or nested calls could be sensitive. Link-library augmentation depends on filename splitting and local file presence, so unusual naming schemes can be missed. `_sanitize_version()` assumes the expected HDF5 version line exists. The config-tool path raises for CMake-built `h5cc` wrappers without link args, which is intentional but may surprise users with nonstandard wrappers.

## Test/Build Signals

Useful signals include pkg-config files with missing high-level libraries, include directories requiring `shared` or `static` subdirectories, serial and versioned `hdf5*.pc` names, C/C++/Fortran wrapper tools, static versus shared wrapper output, and CMake-generated wrapper rejection. Build tests should verify that C++, Fortran, and C high-level libraries appear in correct link order.
