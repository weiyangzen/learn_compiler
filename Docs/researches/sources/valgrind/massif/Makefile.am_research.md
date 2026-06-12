# Research: sources/valgrind/massif/Makefile.am

## Purpose
This Automake fragment builds the Massif heap profiler tool, installs the `ms_print` script, distributes Massif documentation, and builds Massif preload shared objects for primary and optional secondary platforms.

## Important APIs/Data Structures
Important variables include `EXTRA_DIST`, `bin_SCRIPTS = ms_print`, `noinst_PROGRAMS`, `MASSIF_SOURCES_COMMON = ms_main.c`, platform-specific Massif executable variables, `noinst_DSYMS` for Darwin, and platform-specific `vgpreload_massif-...so` variables. The preload shared objects use replacement malloc dependencies and preload linker flags.

## Control Flow
Automake conditionals add secondary-platform executables and preload shared objects when `VGCONF_HAVE_PLATFORM_SEC` is true. A Darwin conditional adds debug-symbol bundles. Custom link commands use `coregrind/link_tool_exe_@VGCONF_OS@` with primary or secondary Valgrind load addresses for the main tool binaries.

## Dependencies
It includes `$(top_srcdir)/Makefile.tool.am`. It depends on configure substitutions for architecture, OS, platform caps, Valgrind load addresses, LTO flags, preload flags, and replacement malloc libraries.

## Integration Points
This file integrates Massif into Valgrind's tool build system and connects the Massif preload shared object to `LIBREPLACEMALLOC`, which is central to heap profiling. `ms_print` is the user-facing postprocessor installed as a script.

## Risks
The main risks are platform-specific variable name expansion, preload shared object linker flags, and replacement malloc dependencies. Empty `_SOURCES` for the preload objects are intentional but fragile if build infrastructure changes its assumptions.

## Test/Build Signals
Building Valgrind should produce `massif-<arch>-<os>` and `vgpreload_massif-<arch>-<os>.so` for configured platforms, plus `ms_print`. On Darwin, `noinst_DSYMS` should cover the generated programs.
