# Research: sources/newlib-cygwin/libgloss/mips/acinclude.m4

## Purpose
Configures MIPS libgloss target-specific object, linker script, BSP, and CRT selections.

## Important APIs/Data Structures
Sets `MIPS_PART_SPECIFIC_OBJ`, `MIPS_PART_SPECIFIC_DEFINES`, `MIPS_SCRIPT_LIST`, `MIPS_BSP_LIST`, and `MIPS_CRT0`, then exports them with `AC_SUBST`.

## Control Flow
Matches `${target}` against MIPS target triplet patterns such as tx39, lsi, mti/img, vr variants, isa32/isa64, and generic mips, assigning the matching BSP/script sets.

## Dependencies
Depends on autoconf shell syntax and target triplet naming conventions.

## Integration Points
Feeds substitutions consumed by `Makefile.in` to decide what MIPS support to build and install.

## Risks
Missing target patterns lead to empty or incorrect BSP lists. Broad generic patterns can mask more specific configuration needs.

## Test/Build Signals
Configure-generated Makefiles should show the expected BSP archives and linker scripts for each target triplet.
