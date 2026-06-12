# Research: sources/yasm/tools/genperf/CMakeLists.txt

## Purpose
CMake target definition for the `genperf` perfect-hash generator.

## Important APIs/Data Structures
Builds `genperf` from `genperf.c`, `perfect.c`, and libyasm support files with `YASM_LIB_DECL` cleared.

## Control Flow
The build file contributes configure/build rules and targets (none visible in this file). Evaluation is performed by CMake, Automake, or generated Makefiles rather than by Yasm at runtime.

## Dependencies
Depends on the corresponding build system, configured substitution variables, toolchain commands, and referenced source files or subdirectories.

## Integration Points
Integrated by inclusion or subdirectory traversal from the broader Yasm build so tools, plugins, catalogs, or bindings are available to dependent targets.

## Risks
Old build-system syntax, hard-coded paths, cross-build host-tool handling, and distribution-list drift are the main risks.

## Test/Build Signals
Configure success, target generation, `make`/CMake build success, and distribution/install target behavior are the relevant signals.
