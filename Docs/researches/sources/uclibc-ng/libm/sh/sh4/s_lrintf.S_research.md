# Research: sources/uclibc-ng/libm/sh/sh4/s_lrintf.S

## Purpose
- Provides the SH4 assembly implementation for `s_lrintf` in the single-precision rounding/conversion family.
- The file exists so SH4 can use target instructions and ABI conventions instead of a generic C fallback.

## Important APIs/Data Structures
- Assembly-visible symbols/macros observed include: `If`, `bf`, `if`, `lrintf`.
- The key data structures are CPU registers, the SH4 floating-point status/control register, and the platform calling convention rather than C structs.

## Control Flow
- The routine accepts a float argument according to the SH4 ABI, performs the requested rounding-to-long conversion, and returns the integer result in the ABI return register.
- It uses straight-line assembly and any included macro conventions to expose the public libm symbol.
- Exception, inexact, and invalid behavior are governed by the target FPU instructions and current FPSCR mode.

## Dependencies
- Depends on the SH4 assembler, ABI, and libm build rules that include `.S` files after preprocessing.
- Depends on architecture headers or macro definitions included by the build environment.

## Integration Points
- Selected by `sources/uclibc-ng/libm/sh/sh4/Makefile.arch` as an architecture-specific replacement or supplement for generic libm rounding conversion routines.
- Links into libm with the same public symbol expected by C callers.

## Risks
- Assembly is sensitive to ABI register assignments, preprocessing defines, and toolchain syntax.
- Rounding-mode interactions must match the C standard contract for `lrintf`/`lroundf` and the rest of libm.
- Cross-architecture build systems must avoid compiling this file for non-SH4 targets.

## Test/Build Signals
- Build participation is through the uClibc libm source lists and architecture `Makefile.arch` filters; successful compilation depends on the target ABI headers selected by the top-level build.
- Useful behavioral tests are boundary-value tests around the public API plus cross-architecture compilation where the file is architecture-specific.
