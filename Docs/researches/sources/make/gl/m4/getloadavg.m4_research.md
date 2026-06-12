# Research: sources/make/gl/m4/getloadavg.m4

## Purpose
Provides gnulib Autoconf macros for detecting `getloadavg` availability, needed libraries, declarations, and replacement prerequisites.

## Important APIs/data structures
Defines `gl_GETLOADAVG`, `gl_PREREQ_GETLOADAVG`, `gl_STDLIB_H`, `gl_STDLIB_MODULE_INDICATOR`, `gl_STDLIB_H_REQUIRE_DEFAULTS`, and `gl_STDLIB_H_DEFAULTS`; substitutes `GETLOADAVG_LIBS` and `HAVE_DECL_GETLOADAVG`.

## Control flow
`gl_GETLOADAVG` first checks libc, then tries libraries such as `elf`, `kvm`, `util`, and `getloadavg`, and falls back to replacement-support probes for `kstat`, `perfstat`, DG/UX, and other systems.  It separately checks declaration headers.  `gl_PREREQ_GETLOADAVG` probes platform-specific replacement needs like `pstat_getdynamic`, SVR4, UMAX, Mach, and `struct nlist` layout.

## Dependencies
Depends on Autoconf, a compiler/linker, system headers/libraries, and gnulib macro infrastructure for warning-on-use/module indicators.

## Integration points
Supports GNU Make's load-average feature and `make_LDADD` through `GETLOADAVG_LIBS` in `Makefile.am`.

## Risks
Library probing order matters and can add unnecessary or unavailable libraries.  Cross-compilation may leave replacement decisions less certain.

## Test/build signals
Configure should produce `GETLOADAVG_LIBS`, `HAVE_GETLOADAVG`, and `HAVE_DECL_GETLOADAVG` values.  Runtime load-average behavior and builds on Solaris/AIX/BSD-like hosts validate the macro paths.
