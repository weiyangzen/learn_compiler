# Research: sources/yasm/tools/genmacro/Makefile.inc

## Purpose
Automake rules for building and using `genmacro` during generated-source creation.

## Important APIs/Data Structures
Defines `noinst_PROGRAMS`, `.mac.c` suffix rule, host compiler commands, and distribution entries.

## Control Flow
The build file contributes configure/build rules and targets (`
genmacro_SOURCES =`, `genmacro_LDADD =`, `genmacro_LINK =`, `
genmacro.$(OBJEXT):`). Evaluation is performed by CMake, Automake, or generated Makefiles rather than by Yasm at runtime.

## Dependencies
Depends on the corresponding build system, configured substitution variables, toolchain commands, and referenced source files or subdirectories.

## Integration Points
Integrated by inclusion or subdirectory traversal from the broader Yasm build so tools, plugins, catalogs, or bindings are available to dependent targets.

## Risks
Old build-system syntax, hard-coded paths, cross-build host-tool handling, and distribution-list drift are the main risks.

## Test/Build Signals
Configure success, target generation, `make`/CMake build success, and distribution/install target behavior are the relevant signals.
