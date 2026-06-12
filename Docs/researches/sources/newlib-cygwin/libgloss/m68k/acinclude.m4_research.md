# Research: sources/newlib-cygwin/libgloss/m68k/acinclude.m4

## Purpose

Adds configure-time detection for which m68k runtime family should be built: classic m68k, ColdFire, or Fido.

## Important APIs and Data Structures

Defines and substitutes `M68K_TARGET`. Uses `AC_PREPROC_IFELSE` probes for `__mcoldfire__` and `__mfido__` on targets matching `fido-*-*` or `m68*-*-*`.

## Control Flow

The macro initializes `M68K_TARGET=m68k`, checks the target triplet, probes preprocessor symbols, updates the variable to `cf` or `fido`, prints the selected family, and calls `AC_SUBST`.

## Dependencies

Depends on Autoconf macros and a target compiler whose preprocessor exposes the family macros. Its result is consumed by `Makefile.in` through `@M68K_TARGET@`.

## Integration Points

This is the configure bridge between compiler target identity and the libgloss build graph. It controls whether ColdFire, Fido, or classic m68k make targets become active.

## Risks

Incorrect compiler predefined macros or a nonmatching target triplet will select the wrong family. The second probe can override the first if both symbols appear, so unusual compiler configurations could be ambiguous.

## Test and Build Signals

A configure run should report the expected target CPU family and generate a Makefile with `TARGET` set to `m68k`, `cf`, or `fido` before any vendor suffix logic.
