# Research: sources/newlib-cygwin/config/override.m4

## Purpose

`override.m4` patches or constrains Autoconf behavior for the GCC tree. It enforces the exact Autoconf version, rejects buggy GNU m4, and backports fixes for older Autoconf macros used by GCC configure scripts.

## Important APIs and Data Structures

- `_GCC_AUTOCONF_VERSION` defaults to `2.69`.
- `_GCC_AUTOCONF_VERSION_CHECK` errors unless the running Autoconf version matches.
- `AC_INIT` is wrapped to run the version check.
- `AC_PREREQ` is temporarily copied/restored so the file is picked up.
- For older Autoconf, `_AC_CHECK_DECL_BODY` and `_AC_CHECK_DECLS` are redefined to handle C++ overloaded declarations.

## Control Flow

When modern Autoconf m4 variables exist, the file defines missing `m4_copy_force`/`m4_rename_force`, installs the exact-version check into `AC_INIT`, validates m4 string behavior, applies a 2.64 workaround for cross compile detection on AVR/RTEMS, and conditionally backports declaration-check macros for versions before 2.66.

## Dependencies

It depends on Autoconf's internal m4 macro names, `m4_PACKAGE_VERSION`, GNU m4 behavior, and the surrounding GCC configure convention that all generated configure scripts use a single approved Autoconf version.

## Integration Points

This file is included by configure.ac files to make generated configure scripts reproducible across the GCC/newlib-cygwin tree. It affects every downstream macro expansion by modifying Autoconf internals before normal checks are emitted.

## Risks

Because it overrides internals, it is highly sensitive to Autoconf upgrades. The exact-version fatal check intentionally prevents mixed-generation scripts; bypassing it can make generated configure files inconsistent. The `AC_PREREQ` shim is unusual and should not be treated as general-purpose Autoconf code.

## Test and Build Signals

Regenerating configure scripts should succeed only with the expected Autoconf and a non-buggy m4. Generated scripts should contain the injected version check, and C++ declaration probes should work for overloaded symbols on older Autoconf baselines.
