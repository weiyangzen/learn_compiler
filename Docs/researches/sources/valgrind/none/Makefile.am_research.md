# Research: sources/valgrind/none/Makefile.am

## Purpose
Builds the `none` Valgrind tool, also known as Nulgrind, for primary and optional secondary platforms.

## Important APIs/Data Structures
The Automake variables define `noinst_PROGRAMS`, `NONE_SOURCES_COMMON`, platform-specific `_SOURCES`, `_CPPFLAGS`, `_CFLAGS`, `_DEPENDENCIES`, `_LDADD`, `_LDFLAGS`, and custom `_LINK` commands.

## Control Flow
Automake includes `Makefile.tool.am`, declares a primary `none-@VGCONF_ARCH_PRI@-@VGCONF_OS@` program, conditionally adds the secondary architecture program, assigns `nl_main.c` as the common source, and routes linking through `coregrind/link_tool_exe_@VGCONF_OS@` with configured load addresses.

## Dependencies
Depends on top-level Valgrind build macros, configured architecture/OS substitutions, tool dependencies, LTO flags, and coregrind's tool-link wrapper.

## Integration Points
This file connects Nulgrind source to Valgrind's tool build framework. The generated binary is used as a minimal tool for tests and as an example of tool registration.

## Risks
Substitution-heavy variable names are fragile if configure variables change. Primary and secondary sections must stay parallel to avoid bi-arch build skew.

## Test/Build Signals
Successful `make` should produce primary and, when configured, secondary `none-*` tool binaries. Link failures usually indicate missing tool dependencies, bad load addresses, or platform macro mismatches.
