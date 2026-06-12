# Research: sources/newlib-cygwin/newlib/libm/machine/xtensa/Makefile.inc

## Purpose
Registers Xtensa machine libm sources and conditionally adds the hardware sqrt override when the Xtensa core advertises FP sqrt support.

## Important APIs/Data Structures
Important build variables are `%C%_src`, `libm_a_CFLAGS_%C%`, `libm_a_SOURCES`, and the `XTENSA_XCHAL_HAVE_FP_SQRT` conditional.

## Control Flow
The make fragment lists fenv sources unconditionally, conditionally appends `ef_sqrt.c`, defines `_LIBM` for this directory, and appends sources to the libm archive.

## Dependencies
Depends on the configure-time conditional from `acinclude.m4` and the Xtensa fenv/sqrt files named in this work item.

## Integration Points
This is the build integration point for Xtensa fenv support and the optional float sqrt implementation selection.

## Risks
Misdetecting the sqrt conditional can either compile an invalid hardware-specific file or miss a hardware acceleration path. Source-list drift can leave Xtensa fenv symbols missing.

## Test/Build Signals
Build signals include configure setting `XTENSA_XCHAL_HAVE_FP_SQRT` correctly and compiling the listed sources with `_LIBM` defined.

## Source Notes
The listed source has 13 lines. Local includes: None visible in this file.. Local exported/defined functions detected: None visible in this file..

