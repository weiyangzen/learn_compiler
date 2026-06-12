# Research: sources/yasm/tools/python-yasm/Makefile.inc

## Purpose
Automake fragment for optional Python bindings generated via Pyxelator and Cython/Pyrex.

## Important APIs/Data Structures
Defines `_yasm.pxi`, `yasm.pyx`, `yasm_python.c`, `python-setup.txt`, `.python-build`, install, and uninstall targets.

## Control Flow
The build file contributes configure/build rules and targets (`PYBINDING_DEPS  =`, `_yasm.pxi:`, `yasm.pyx:`, `yasm_python.c:`, `python-setup.txt:`, `
.python-build:`, `python-build:`, `
python-install:`, `
python-uninstall:`, `
python-build:`, `python-install:`, `python-uninstall:`). Evaluation is performed by CMake, Automake, or generated Makefiles rather than by Yasm at runtime.

## Dependencies
Depends on the corresponding build system, configured substitution variables, toolchain commands, and referenced source files or subdirectories.

## Integration Points
Integrated by inclusion or subdirectory traversal from the broader Yasm build so tools, plugins, catalogs, or bindings are available to dependent targets.

## Risks
Old build-system syntax, hard-coded paths, cross-build host-tool handling, and distribution-list drift are the main risks.

## Test/Build Signals
Configure success, target generation, `make`/CMake build success, and distribution/install target behavior are the relevant signals.
