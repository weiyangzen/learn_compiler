# Research: sources/valgrind/lackey/Makefile.am

## Purpose
This Automake fragment builds the Lackey Valgrind tool for the configured primary platform and, when available, the secondary platform. It also distributes Lackey's manual XML.

## Important APIs/Data Structures
Important Automake variables include `EXTRA_DIST`, `noinst_PROGRAMS`, `LACKEY_SOURCES_COMMON`, platform-specific `_SOURCES`, `_CPPFLAGS`, `_CFLAGS`, `_DEPENDENCIES`, `_LDADD`, `_LDFLAGS`, and custom `_LINK` commands. The only common source is `lk_main.c`.

## Control Flow
Automake conditionals gate secondary-platform output with `if VGCONF_HAVE_PLATFORM_SEC`. The custom link rules call `coregrind/link_tool_exe_@VGCONF_OS@` with primary or secondary Valgrind load addresses.

## Dependencies
It includes `$(top_srcdir)/Makefile.tool.am`, which supplies shared Valgrind tool build variables. It depends on configure substitutions such as `VGCONF_ARCH_PRI`, `VGCONF_OS`, platform caps, `VALT_LOAD_ADDRESS_PRI`, and `VALT_LOAD_ADDRESS_SEC`.

## Integration Points
The fragment integrates Lackey into Valgrind's multi-platform tool build system. It consumes common tool dependencies and link flags supplied by coregrind build infrastructure.

## Risks
The main risks are mismatched Automake variable names generated from configure substitutions and incorrect custom link flags. Since Lackey has only one source file, source-list risk is low, but platform-specific macro expansion must match Valgrind naming conventions exactly.

## Test/Build Signals
Running Automake/configure and building Lackey for primary and secondary platforms is the relevant signal. The generated binaries should be named `lackey-<arch>-<os>`.
