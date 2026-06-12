# Research: sources/yasm/m4/lib-ld.m4

## Purpose
Determines linker behavior and library path flags for Autoconf library discovery.

## Important APIs/Data Structures
Defines `AC_LIB_PROG_LD` and related linker helper logic.

## Control Flow
Finds the linker, checks GNU ld behavior, and prepares variables used by lib-link/lib-prefix macros.

## Dependencies
Autoconf, compiler driver, linker, and host canonicalization.

## Integration Points
Integrates nonstandard library path handling for gettext/iconv dependencies.

## Risks
Risk is compiler wrappers or cross linkers being misidentified.

## Test/Build Signals
Signal is configure linker variables consumed by later library checks.
