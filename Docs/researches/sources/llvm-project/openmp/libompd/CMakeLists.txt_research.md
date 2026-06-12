# Research: sources/llvm-project/openmp/libompd/CMakeLists.txt

## Purpose
This CMake file controls optional building of libompd and its GDB plugin support for OpenMP debugging.

## Important APIs/Data Structures
It finds Python3 interpreter/development components, defines `LIBOMP_OMPD_GDB_SUPPORT` defaulting to Python availability, finds `gdb`, sets `OMPD_INCLUDE_PATH`, and conditionally adds `src`, `gdb-plugin`, and `test` subdirectories.

## Control Flow
If `LIBOMP_OMPD_SUPPORT` is enabled, the libompd source directory is added. If GDB plugin support is also enabled, `gdb-plugin` is added. Tests are added only when a `gdb` executable is found.

## Dependencies
It depends on CMake Python3 discovery, optional GDB discovery, and the higher-level `LIBOMP_OMPD_SUPPORT` option from the OpenMP/libomp configuration.

## Integration Points
Included by top-level `openmp/CMakeLists.txt` in host runtime builds. It bridges libompd library build, Python/GDB plugin build, and optional plugin tests.

## Risks
Python development headers/libraries can affect plugin module builds. Missing GDB disables tests even when the plugin itself is built.

## Test/Build Signals
Configuration should add libompd targets when support is enabled. Presence of GDB controls whether OMPD tests are configured.
