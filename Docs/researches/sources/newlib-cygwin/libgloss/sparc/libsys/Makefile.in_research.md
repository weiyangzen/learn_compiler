# Research: sources/newlib-cygwin/libgloss/sparc/libsys/Makefile.in

## Purpose
This makefile builds and installs the `libsys` SPARC syscall library and startup object generated from templates.

## Important APIs/Data Structures
Key variables are `CFILES`, `SFILES`, `SFILES_R`, `TEMPLATE_SFILES`, `TEMPLATE_SFILES_R`, `REENTRANT_OFILES`, and `OFILES`. It builds `libsys.a` and `libsys-crt0.o`.

## Control Flow
Suffix rules compile normal and `_r.o` reentrant variants. The `stamp-srcs` rule preprocesses `template.S` and `template_r.S` with `func=<syscall>` to create concrete assembly stubs, then archives all objects into `libsys.a`.

## Dependencies
It depends on configure substitutions, newlib flags, `template.S`, `template_r.S`, and syscall support files in the same directory.

## Integration Points
This is configured for SPARC libsys targets from `acinclude.m4`, especially `sparclet-*-aout*`. It bridges newlib reentrant syscall expectations to generated assembly stubs.

## Risks
Generated sources depend on sed/preprocessor transformations, including converting leading underscores in `template_r.S` back into preprocessor directives. Object lists must stay aligned with template syscall names.

## Test/Build Signals
Build signals are creation of generated `*.S`, `libsys.a`, and `libsys-crt0.o`, plus successful install to the target lib directory.
