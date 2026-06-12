# Research: sources/valgrind/drd/Makefile.am

## Purpose

`drd/Makefile.am` defines how Valgrind's DRD tool and its preload library are built. It declares public/private headers, common source sets, platform-specific tool binaries, preload shared objects, compiler flags, linker wrappers, and distributed documentation artifacts.

## Important APIs/data structures

- `pkginclude_HEADERS = drd.h` installs the public DRD client header.
- `noinst_HEADERS` lists internal headers and some implementation `.c` files treated as non-installed support sources.
- `DRD_CFLAGS` centralizes optimization and warning flags, including `-O2`, extra warnings, and selected suppressions.
- `DRD_SOURCES_COMMON` lists core DRD tool sources: barriers, client objects/requests, condition variables, errors, happens-before logic, load/store tracking, main logic, malloc wrappers, mutexes, rwlocks, semaphores, and suppressions.
- Platform targets build `drd-@VGCONF_ARCH_PRI@-@VGCONF_OS@` and optionally a secondary-architecture binary.
- `VGPRELOAD_DRD_SOURCES_COMMON` lists intercept sources for libstdc++, pthreads, QtCore, string/memory functions, and Darwin-specific intercepts when configured.

## Control flow

Automake includes `Makefile.tool.am`, expands configured architecture/OS variables, and creates build rules for the main DRD executable(s) and `vgpreload_drd-...so` preload library/libraries. Main tool links use `coregrind/link_tool_exe_@VGCONF_OS@` with configured load addresses. Preload libraries use platform preload flags and replacement malloc dependencies. Darwin builds also declare dSYM outputs.

## Dependencies

This file depends on Valgrind's top-level Automake variables, platform configuration substitutions, tool dependency variables, preload linker flags, and replacement malloc libraries. It references documentation files under `docs/`.

## Integration points

DRD runtime functionality is split between the core tool executable and preload intercept shared library declared here. The public `drd.h` integrates user client requests. Tests and manuals outside this subset rely on the tool names and installed header.

## Risks

Duplicated primary/secondary architecture stanzas must stay synchronized. Missing sources in `DRD_SOURCES_COMMON` or `VGPRELOAD_DRD_SOURCES_COMMON` can produce architecture-specific build failures. Warning flags such as `-Wswitch-enum` may expose new enum-handling issues when source enums change. Platform-specific Darwin additions require conditional maintenance.

## Test/build signals

Signals include successful `make` of primary and optional secondary DRD binaries, successful preload `.so` builds, correct installed public header packaging, and clean distribution checks for `EXTRA_DIST`. `Testing.txt` provides additional symbol-wrapping checks and regression commands.
