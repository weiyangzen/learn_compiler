# Research: sources/uclibc-ng/libm/i386/Makefile.arch

## Purpose

This makefile includes i386-specific libm sources in uClibc-ng static and shared library builds when fenv support is enabled.

## Important APIs and Data Structures

Important variables are `UCLIBC_HAS_FENV`, `libm_ARCH_SRC`, `libm_ARCH_OBJ`, `libm_ARCH_OBJS`, `DOPIC`, `libm-a-y`, and `libm-so-y`. The source list is generated with a wildcard over the i386 architecture directory.

## Control Flow

If `UCLIBC_HAS_FENV=y`, all i386 `.c` architecture sources are mapped to object paths. Static libm receives either normal or PIC objects depending on `DOPIC`, while shared libm receives PIC `.os` objects.

## Dependencies

It depends on parent uClibc-ng make rules for architecture path variables, object suffix rules, and aggregate library lists.

## Integration Points

This file is the build bridge from the i386 fenv source files to the final libm archives. Without it, the architecture-specific x87 fenv functions are not linked.

## Risks

Wildcard inclusion can unintentionally pick up new files. A disabled or mis-set `UCLIBC_HAS_FENV` silently drops the entire fenv implementation for i386.

## Test and Build Signals

Signals are i386 static/shared libm build logs showing each fenv object and successful builds in PIC and non-PIC configurations.
