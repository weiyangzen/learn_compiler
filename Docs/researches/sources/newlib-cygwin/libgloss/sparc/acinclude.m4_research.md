# Research: sources/newlib-cygwin/libgloss/sparc/acinclude.m4

## Purpose
This Autoconf fragment classifies SPARC target CPUs and exposes conditionals used by the SPARC libgloss build.

## Important APIs/Data Structures
It sets and substitutes `SPARC_CPU` and `SPARC_CYGMONLDSCRIPTTEMPL`, and defines Automake conditionals `SPARC_BUILD_CYGMON`, `SPARC_BUILD_SPLET`, and `SPARC_BUILD_SLITE`.

## Control Flow
The `target_cpu` case statement maps `sparclite*` and `sparc86x*` to `SLITE`, `sparclet*` to `SPLET` with Cygmon disabled, and `sparc64*` to `SPARC64`. A second case chooses the Cygmon linker-script template and configures `sparc/libsys/Makefile` for `sparclet-*-aout*`.

## Dependencies
It depends on Autoconf/Automake macros `AC_SUBST`, `AM_CONDITIONAL`, and `AC_CONFIG_FILES`, plus the surrounding configure script's `target_cpu` value.

## Integration Points
`Makefile.inc` consumes these substitutions and conditionals to select libraries, startup files, and linker-script templates.

## Risks
Unsupported or unexpected CPU triplets fall back to generic `SPARC`, which may build the wrong support library. Conditional names must remain synchronized with `Makefile.inc`.

## Test/Build Signals
Configure output should show the expected `SPARC_CPU` and generated makefiles. Build validation is variant-specific artifact selection for sparclite, sparclet, sparc64, and generic sparc targets.
