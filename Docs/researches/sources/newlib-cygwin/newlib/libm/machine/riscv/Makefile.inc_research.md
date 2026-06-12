# Research: sources/newlib-cygwin/newlib/libm/machine/riscv/Makefile.inc

## Purpose

This automake fragment lists the RISC-V machine-specific libm sources currently selected for sqrt and fenv support.

## Important APIs/Data Structures

- `%C%_src` includes `e_sqrt.c`, `ef_sqrt.c`, `fe_dfl_env.c`, `feclearexcept.c`, and `fegetenv.c`.
- `libm_a_SOURCES += $(%C%_src)` appends them to the library build.

## Control Flow

Automake expands the RISC-V machine directory and compiles these files into `libm.a` for RISC-V multilibs.

## Dependencies

It depends on Newlib's automake infrastructure and RISC-V feature macros consumed by the individual sources.

## Integration Points

This is the build integration point for RISC-V hardware sqrt and the subset of fenv routines present in this file group.

## Risks

The source list must stay aligned with available fenv implementations; missing entries leave unresolved APIs, while unguarded hardware files can fail on soft-float targets.

## Test/Build Signals

Build signals include generated makefiles containing these sources and successful RISC-V hard-float and soft-float libm builds.
