# Research: sources/newlib-cygwin/newlib/libm/machine/arm/Makefile.inc

## Purpose

This automake fragment lists the ARM machine-specific libm sources that should be compiled into `libm.a`.

## Important APIs/Data Structures

- `%C%_src` contains ARM sqrt, rounding, FMA, and fenv implementation files.
- `libm_a_SOURCES += $(%C%_src)` adds the list to the library build.
- The entries include both double and float variants plus exception/rounding environment routines.

## Control Flow

Automake expands `%D%` to the ARM machine directory and `%C%` to a unique variable prefix, then appends all listed sources to the libm archive source set.

## Dependencies

The fragment depends on Newlib's generated make infrastructure and on configure selecting `libm/machine/arm` as the active machine directory.

## Integration Points

It is the build integration point that makes ARM's VFP/FPCR-aware routines override or supplement generic libm files.

## Risks

Missing an entry silently drops a target-specific optimization or fenv API from ARM builds; adding a file without the right feature guards can break soft-float or older-architecture configurations.

## Test/Build Signals

Build signals are generated makefiles containing these sources and successful ARM multilib builds across hard-float, soft-float, ARMv6/VFP, and ARMv8 configurations.
