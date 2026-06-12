# Research: sources/uclibc-ng/libm/kvx/Makefile.arch

## Purpose

This makefile includes KVX-specific libm architecture sources in static and shared builds when fenv support is enabled.

## Important APIs and Data Structures

Important variables are `UCLIBC_HAS_FENV`, `libm_ARCH_DIR`, `libm_ARCH_SRC`, `libm_ARCH_OBJ`, `libm_ARCH_OBJS`, `DOPIC`, `libm-a-y`, and `libm-so-y`.

## Control Flow

When fenv support is enabled it wildcard-discovers KVX `.c` files, maps them to object paths, adds normal or PIC objects to static libm depending on `DOPIC`, and always adds PIC objects to shared libm.

## Dependencies

It depends on top-level uClibc-ng make definitions for architecture directories, output paths, object suffix transforms, and aggregate library variables.

## Integration Points

This is the build integration point for KVX fenv functions. It ensures the Coolidge `$cs` register implementations are linked into libm for the target architecture.

## Risks

Risks include wildcard inclusion of unintended sources and silent omission when `UCLIBC_HAS_FENV` is unset or parent make variables change.

## Test and Build Signals

Signals are KVX static/shared libm build logs showing the expected fenv objects under PIC and non-PIC modes.
