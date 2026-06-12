# Research: sources/valgrind/exp-bbv/Makefile.am

## Purpose
This Automake file builds the experimental `exp-bbv` Valgrind tool for the configured primary platform and, when available, a secondary platform. It wires `bbv_main.c` into the common Valgrind tool build infrastructure.

## Important APIs/data structures
The main Automake variables are `noinst_PROGRAMS`, `BBV_SOURCES_COMMON`, per-platform `_SOURCES`, `_CPPFLAGS`, `_CFLAGS`, `_DEPENDENCIES`, `_LDADD`, `_LDFLAGS`, and custom `_LINK` commands. `EXTRA_DIST` includes `docs/bbv-manual.xml`.

## Control flow
The file includes `Makefile.tool.am`, declares `exp-bbv-@VGCONF_ARCH_PRI@-@VGCONF_OS@`, and conditionally declares `exp-bbv-@VGCONF_ARCH_SEC@-@VGCONF_OS@`. Each platform-specific target is assigned `bbv_main.c`, the appropriate platform flags/dependencies, and a link command through `coregrind/link_tool_exe_@VGCONF_OS@` with the configured load address.

## Dependencies
It depends on Valgrind's generated configuration substitutions such as `VGCONF_ARCH_PRI`, `VGCONF_OS`, `VGCONF_PLATFORM_PRI_CAPS`, `VALT_LOAD_ADDRESS_PRI`, and their secondary-platform equivalents. It also depends on shared tool variables provided by `Makefile.tool.am`.

## Integration points
This file is the build-system entry point for `exp-bbv/bbv_main.c`. It integrates the tool with Valgrind's multi-architecture build naming and linker wrapper conventions.

## Risks
The target variable names are generated from configure substitutions, so mismatches in platform capitalization or missing generated variables can break Automake expansion. Secondary-platform support is conditional; tests or packaging that assume both binaries exist must check `VGCONF_HAVE_PLATFORM_SEC`.

## Test/build signals
A successful build produces one or two `exp-bbv-<arch>-<os>` noinst tool binaries. Link failures usually point to incorrect platform flags, missing tool dependencies, or load-address/linker-wrapper issues.
