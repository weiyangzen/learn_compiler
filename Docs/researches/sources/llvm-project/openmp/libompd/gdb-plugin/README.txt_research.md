# Research: sources/llvm-project/openmp/libompd/gdb-plugin/README.txt

## Purpose
This README explains how to use the OMPD GDB plugin for debugging C/C++ OpenMP programs.

## Important APIs/Data Structures
It documents environment variables and commands rather than code APIs: `LD_LIBRARY_PATH`, `OMP_DEBUG=enabled`, compilation with `-g -fopenmp`, plugin loading through `gdb -x .../ompd/__init__.py`, and GDB commands such as `ompd init`, `ompd icvs`, `ompd parallel`, `ompd threads`, `ompd bt`, and `ompd step`.

## Control Flow
The documented workflow is: make `libompd.so` discoverable, enable OpenMP debugging, compile an OpenMP binary dynamically linked to `libomp.so`, launch GDB with the plugin, run `ompd init`, continue from the temporary breakpoint, and use OMPD subcommands/breakpoints.

## Dependencies
It depends on libompd, libomp, GDB with Python 3.5 or newer, a dynamically linked OpenMP program, and debug information.

## Integration Points
The README aligns with the plugin package built by `gdb-plugin/CMakeLists.txt` and the Python entry point in `ompd/__init__.py`.

## Risks
It explicitly notes device offload debugging is not supported. Static linking or missing `LD_LIBRARY_PATH` setup can prevent OMPD initialization.

## Test/Build Signals
There is no build signal from the README. Manual validation is successful plugin load, `ompd init`, and working OMPD commands inside GDB.
