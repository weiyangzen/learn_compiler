# Research: sources/yasm/tools/genperf/Makefile.inc

## Purpose
Automake rules for building and invoking `genperf` as a build-host tool.

## Important APIs/Data Structures
Defines `.gperf.c` generation, host compiler object rules, `genperf_LDADD`, and distribution entries.

## Control Flow
The build file contributes configure/build rules and targets (`.gperf.c:`, `
genperf_SOURCES =`, `genperf_LDADD  =`, `genperf_LINK =`, `
genperf.$(OBJEXT):`, `
gp-perfect.$(OBJEXT):`, `
gp-phash.$(OBJEXT):`, `
gp-xmalloc.$(OBJEXT):`, `
gp-xstrdup.$(OBJEXT):`). Evaluation is performed by CMake, Automake, or generated Makefiles rather than by Yasm at runtime.

## Dependencies
Depends on the corresponding build system, configured substitution variables, toolchain commands, and referenced source files or subdirectories.

## Integration Points
Integrated by inclusion or subdirectory traversal from the broader Yasm build so tools, plugins, catalogs, or bindings are available to dependent targets.

## Risks
Old build-system syntax, hard-coded paths, cross-build host-tool handling, and distribution-list drift are the main risks.

## Test/Build Signals
Configure success, target generation, `make`/CMake build success, and distribution/install target behavior are the relevant signals.
