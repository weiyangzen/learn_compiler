# Research: sources/pkgconf/configure.ac

## Purpose
`configure.ac` is the Autotools configuration script for pkgconf. It declares package metadata, compiler feature checks, generated config headers, install path defaults, and build summary output.

## Important APIs and Data Structures
Key Autoconf/Automake macros include `AC_PREREQ`, `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_MACRO_DIR`, `AX_CHECK_COMPILE_FLAG`, `AC_CONFIG_HEADERS`, `AC_CHECK_DECLS`, `AC_CHECK_HEADERS`, `AM_INIT_AUTOMAKE`, `AM_SILENT_RULES`, `LT_INIT`, `AC_SYS_LARGEFILE`, `AC_ARG_WITH`, `AC_SUBST`, compiler/tool checks, `AC_CONFIG_FILES`, and `AC_OUTPUT`.

Configurable substitutions are `PERSONALITY_PATH`, `PKG_DEFAULT_PATH`, `SYSTEM_LIBDIR`, and `SYSTEM_INCLUDEDIR`. Declaration checks drive compatibility wrappers for functions such as `strndup`, `pledge`, `unveil`, `readlinkat`, and `reallocarray`.

## Control Flow
Autoconf expands this file into `configure`. The script checks compiler flags, emits `libpkgconf/config.h`, initializes Automake/Libtool, computes default path variables from `--with-*` options or install prefixes, checks required tools, generates `Makefile` and `libpkgconf.pc`, then prints a build configuration summary.

## Dependencies
It depends on Autoconf 2.71, Automake, Libtool, and the external `AX_CHECK_COMPILE_FLAG` macro in the configured macro path. It assumes source layout rooted at `cli/main.c`.

## Integration Points
Generated `libpkgconf/config.h` is included throughout the C sources and controls fallback stubs and platform feature paths. Substituted path values become defaults for package search paths, personality search paths, and system include/library filtering.

## Risks
Incorrect `SYSTEM_LIBDIR` or `SYSTEM_INCLUDEDIR` defaults directly affect filtering behavior in CLI output. Missing macro definitions for `AX_CHECK_COMPILE_FLAG` would break autoreconf. The script warns but still defaults system paths when not supplied, so packaging must pass target-appropriate values.

## Test and Build Signals
Run `autoreconf -fi`, `./configure`, inspect the printed path summary, and build. Test configurations should include explicit `--with-pkg-config-dir`, `--with-personality-dir`, `--with-system-libdir`, and `--with-system-includedir`, plus platforms lacking BSD/OpenBSD functions to validate generated fallback macros.
