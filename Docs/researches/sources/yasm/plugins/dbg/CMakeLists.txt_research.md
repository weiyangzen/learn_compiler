# Research: sources/yasm/plugins/dbg/CMakeLists.txt

## Purpose
CMake recipe for building the debug object-format plugin outside the main tree.

## Important APIs/Data Structures
Defines `dbgmod`, locates Yasm executable, headers, and library, builds shared library `dbgmod`, links libyasm, and installs to `lib/yasm`.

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
