# Research: sources/yasm/m4/lib-link.m4

## Purpose
Provides reusable Autoconf macros for locating and linking external libraries with dependencies.

## Important APIs/Data Structures
Defines macros such as `AC_LIB_LINKFLAGS`, `AC_LIB_HAVE_LINKFLAGS`, `AC_LIB_LINKFLAGS_BODY`, `AC_LIB_APPENDTOVAR`, and supporting helpers.

## Control Flow
Normalizes library names, searches prefix directories, computes include/lib flags, tests links with optional dependent libraries, and substitutes variables for normal and libtool builds.

## Dependencies
Autoconf, `lib-ld.m4`, `lib-prefix.m4`, compiler/linker behavior, and shell variable manipulation.

## Integration Points
Integrates gettext/iconv and other optional libraries into configure without hardcoding paths.

## Risks
Risk is complex quoting, duplicate flags, cross-compilation uncertainty, and platform-specific linker semantics.

## Test/Build Signals
Signal is configure substituting `LIB*`, `LTLIB*`, and `INC*` variables and successful link tests.
