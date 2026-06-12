# Research: sources/newlib-cygwin/libgloss/mcore/acinclude.m4

## Purpose
Autoconf fragment selecting MCore ELF versus PE board artifacts from the target triplet.

## Important APIs/Data Structures
`MCORE_BUILD_ELF`, `MCORE_BUILD_PE`, `AS_CASE`, `AM_CONDITIONAL`.

## Control Flow
Initializes both booleans false, matches `mcore-*-elf` or `mcore-*-pe`, and exports Automake conditionals.

## Dependencies
Depends on Autoconf/Automake macros and the configured `${target}` value.

## Integration Points
Feeds `Makefile.inc` so only the matching MCore linker/spec files are installed.

## Risks
Unrecognized target triplets leave both conditionals false, omitting board linker/spec install data.

## Test/Build Signals
Build signal is configure output with exactly one target conditional true for supported MCore targets.
