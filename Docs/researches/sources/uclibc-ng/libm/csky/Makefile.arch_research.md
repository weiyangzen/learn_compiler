# Research: sources/uclibc-ng/libm/csky/Makefile.arch

## Purpose

This architecture makefile wires CSKY-specific libm sources into uClibc-ng builds when floating-environment support is enabled.

## Important APIs and Data Structures

Important build variables are `UCLIBC_HAS_FENV`, `libm_ARCH_DIR`, `libm_ARCH_SRC`, `libm_ARCH_OBJ`, `libm_ARCH_OBJS`, `DOPIC`, `libm-a-y`, and `libm-so-y`. The wildcard source list discovers all `.c` files in the CSKY libm architecture directory.

## Control Flow

When `UCLIBC_HAS_FENV=y`, it expands CSKY `.c` sources into object paths. It always assigns `libm_ARCH_OBJS`, then adds either `.o` or `.os` objects to the static library depending on `DOPIC`, and adds `.os` objects to the shared library list.

## Dependencies

It depends on the top-level uClibc-ng make rules defining architecture directories, output directories, PIC mode, and libm aggregate variables.

## Integration Points

This is the build integration point that makes CSKY fenv entry points available to static and shared libm. Missing this file or disabling `UCLIBC_HAS_FENV` excludes the CSKY fenv implementations from the build.

## Risks

The wildcard can accidentally include new experimental `.c` files as exported libm objects. Build-variable drift in the parent make system can also leave `libm_ARCH_OBJ` empty or map objects to the wrong output directory.

## Test and Build Signals

Signals are CSKY static and shared libm builds under both `DOPIC=y` and non-PIC modes, plus inspection that all expected fenv object names appear in the link commands.
