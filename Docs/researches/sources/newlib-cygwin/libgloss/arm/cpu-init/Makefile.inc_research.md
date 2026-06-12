# Research: sources/newlib-cygwin/libgloss/arm/cpu-init/Makefile.inc

## Purpose

`arm/cpu-init/Makefile.inc` adds the ARM AEM CPU initialization object to installed libgloss data.

## Important APIs and Data Structures

The fragment appends `aem-init.o` to `multilibtool_DATA` and defines an assembly rule compiling `rdimon-aem.S` with `-DSEMIHOST_V2 -DARM_RDI_MONITOR`.

## Control Flow

When included by `arm/Makefile.inc`, the rule produces a semihosting-aware CPU-init object for validation profile specs.

## Dependencies

It depends on parent Automake variables, `CPPASCOMPILE`, and `rdimon-aem.S`.

## Integration Points

The object integrates with ARM startup hooks for validation models that need early CPU and exception setup.

## Risks

It assumes monitor-enabled semihosting flags and a target compatible with the assembly source.

## Test and Build Signals

Build signals are successful `aem-init.o` assembly. Runtime signals are early CPU initialization completing before `main`.
