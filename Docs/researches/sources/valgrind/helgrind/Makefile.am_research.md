# Research: sources/valgrind/helgrind/Makefile.am

## Purpose
Automake build manifest for the Helgrind Valgrind tool executable and preload shared object.

## Important APIs/Data Structures
Declares installed public header `helgrind.h`, internal headers, `HELGRIND_SOURCES_COMMON`, platform-specific `helgrind-<arch>-<os>` programs, and `vgpreload_helgrind-<arch>-<os>.so` preload programs.

## Control Flow
The makefile includes shared tool build rules, lists extra documentation, defines common source sets, then instantiates primary and optional secondary architecture builds using configured CPPFLAGS/CFLAGS/dependencies/LDADD/LDFLAGS. Tool executables are linked through `coregrind/link_tool_exe_<os>`, and preload libraries use preload-specific flags and replacement malloc dependencies.

## Dependencies
Depends on Valgrind's generated platform variables, coregrind tool linker scripts, replacement malloc libraries, automake conditionals, and source files such as `hg_main.c`, `hg_errors.c`, `hg_lock_n_thread.c`, and `libhb_core.c`.

## Integration Points
This file connects Helgrind's runtime sources, public annotation header, preload intercepts, and manual files to the broader Valgrind build.

## Risks
Platform variable names are generated and must match configure output. Source-set omissions can produce incomplete tool builds. Preload and tool binaries have different link requirements, so flag drift can break one while the other still builds.

## Test/Build Signals
Healthy signals are successful creation of `helgrind-@VGCONF_ARCH_PRI@-@VGCONF_OS@`, optional secondary tool, and matching `vgpreload_helgrind` shared objects.
