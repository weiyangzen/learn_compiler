# Research: sources/pkgconf/pkg.m4

## Purpose
Provides Autoconf macros compatible with pkg-config/pkgconf consumers, allowing configure scripts to locate pkg-config, query modules, derive compiler/linker flags, and expose pkg-config installation directories.

## Important APIs/Data Structures
Public macros include `PKG_PREREQ`, `PKG_PROG_PKG_CONFIG`, `PKG_CHECK_EXISTS`, `PKG_CHECK_MODULES`, `PKG_CHECK_MODULES_STATIC`, `PKG_INSTALLDIR`, `PKG_NOARCH_INSTALLDIR`, `PKG_CHECK_VAR`, `PKG_WITH_MODULES`, `PKG_HAVE_WITH_MODULES`, and `PKG_HAVE_DEFINE_WITH_MODULES`. Internal helpers include `_PKG_CONFIG` and `_PKG_SHORT_ERRORS_SUPPORTED`.

## Control Flow
`PKG_PROG_PKG_CONFIG` locates a usable tool and version; check macros call pkg-config commands, cache outputs in `pkg_cv_*`, set `<PREFIX>_CFLAGS` and `<PREFIX>_LIBS`, and dispatch found/not-found actions. Directory macros create `--with-*pkgconfigdir` configure options and substitute Makefile variables.

## Dependencies
Depends on Autoconf/M4 primitives such as `AC_DEFUN`, `AC_REQUIRE`, `AC_ARG_VAR`, `AC_ARG_WITH`, `AC_SUBST`, `AS_CASE`, `AS_IF`, and an external pkg-config-compatible executable.

## Integration Points
Installed to `share/aclocal` by Meson so third-party Autotools projects can use pkgconf as their pkg-config implementation.

## Risks
Shell quoting and M4 expansion order are fragile; first-call `AC_REQUIRE` behavior can surprise conditional configure logic; environment overrides bypass pkg-config queries; static mode mutates `PKG_CONFIG` temporarily and must restore it.

## Test/Build Signals
Autotools consumers validate this file by running `aclocal`, `autoconf`, and `./configure` with macros such as `PKG_CHECK_MODULES`; pkgconf's Meson install path also checks that the file is packaged.
