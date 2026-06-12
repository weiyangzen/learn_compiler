# Research: sources/newlib-cygwin/newlib/libm/machine/i386/Makefile.inc

## Purpose

This automake fragment lists the i386 machine-specific libm fast paths and fenv support files for inclusion in `libm.a`.

## Important APIs/Data Structures

- `%C%_src` includes x87 assembly helpers, C wrappers for exp/pow/rint/lrint families, helper headers, and fenv source files.
- `libm_a_SOURCES += $(%C%_src)` appends them to the archive.
- The list is guarded inside the files themselves by `_SOFT_FLOAT` or include-wrapper behavior.

## Control Flow

The build system expands `%D%` to this directory and compiles/assembles the listed files as part of the i386 libm machine directory.

## Dependencies

It depends on Newlib's automake machinery and on assembler/compiler support for i386 x87 code when soft-float is not selected.

## Integration Points

This is the integration point that selects i386 x87 implementations over generic libm routines and includes the shared x86 fenv implementation.

## Risks

Omitting a source loses an optimized helper or required fenv symbol; adding unguarded hardware code would break `_SOFT_FLOAT` multilibs. Header-only helper files are intentionally listed for distribution/build tracking.

## Test/Build Signals

Build signals include generated makefiles containing the complete source list and successful i386 hard-float and soft-float multilib builds.
