# Research: sources/newlib-cygwin/newlib/libm/machine/powerpc/Makefile.inc

## Purpose

This automake fragment lists the `powerpc` machine-specific fenv files that are compiled into Newlib `libm.a`.

## Important APIs/Data Structures

- `%C%_src` enumerates `feclearexcept`, `fegetenv`, `fegetexceptflag`, `fegetround`, `feholdexcept`, `fenv.c`, `feraiseexcept`, `fesetenv`, `fesetexceptflag`, `fesetround`, `fetestexcept`, and `feupdateenv`.
- `libm_a_SOURCES += $(%C%_src)` appends them to the archive source list.

## Control Flow

The build system expands `%D%` and compiles these wrappers, most of which include or instantiate inline fenv definitions from machine headers.

## Dependencies

It depends on Newlib's automake infrastructure and the `powerpc` machine fenv headers selected by `<fenv.h>`.

## Integration Points

This file is the build integration point for `powerpc` floating-point environment support.

## Risks

A missing source causes unresolved public fenv APIs; an extra or mismatched source can duplicate symbols. The fragment must track the functions actually provided by the machine fenv headers.

## Test/Build Signals

Build signals include successful `powerpc` libm builds and visible fenv objects in the archive. Runtime signals include correct exception flags, rounding modes, and environment save/restore on `powerpc` hardware or emulator.
