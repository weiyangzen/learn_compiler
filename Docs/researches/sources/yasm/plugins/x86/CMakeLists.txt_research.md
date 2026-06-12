# Research: sources/yasm/plugins/x86/CMakeLists.txt

## Purpose
CMake recipe for an out-of-tree x86 architecture plugin including generated instruction lookup tables.

## Important APIs/Data Structures
Uses `YASM_GENPERF` for `x86insn_nasm.c` and `x86insn_gas.c`, builds shared `x86mod`, and links libyasm.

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
