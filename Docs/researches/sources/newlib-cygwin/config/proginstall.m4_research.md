# Research: sources/newlib-cygwin/config/proginstall.m4

## Purpose

`proginstall.m4` backports a newer `AC_PROG_INSTALL` implementation for older Autoconf versions. It finds a BSD-compatible install program that can install multiple files in one invocation.

## Important APIs and Data Structures

- `AC_PROG_INSTALL` is redefined only when Autoconf is older than 2.62.
- Substitutions include `INSTALL`, `INSTALL_PROGRAM`, `INSTALL_SCRIPT`, and `INSTALL_DATA`.
- `ac_cv_path_install` caches the selected install command.

## Control Flow

The macro scans PATH while rejecting known incompatible install locations and scripts. It tests candidate `ginstall`, `scoinst`, and `install` programs by installing two files into a temporary directory. If no candidate passes, it falls back to `install-sh`. It then sets program, script, and data install substitutions, with data using `-m 644`.

## Dependencies

It depends on Autoconf path-walking internals, `AC_CONFIG_AUX_DIR_DEFAULT`, `install-sh`, executable suffix variables, shell file operations, and known platform install command quirks.

## Integration Points

Packages generated with older Autoconf use this macro wherever `AC_PROG_INSTALL` is required. gettext and PO setup require install support for generated Makefiles.

## Risks

This is version-gated compatibility code; with newer Autoconf it should not redefine anything. The candidate test performs real file operations in the configure directory, so cleanup must remain correct. Caching an install path from a removed source directory is explicitly avoided only in the fallback path.

## Test and Build Signals

Configure should report a BSD-compatible install command. `make install` should use `INSTALL_PROGRAM`, `INSTALL_SCRIPT`, and `INSTALL_DATA` correctly, including multi-file installation support.
