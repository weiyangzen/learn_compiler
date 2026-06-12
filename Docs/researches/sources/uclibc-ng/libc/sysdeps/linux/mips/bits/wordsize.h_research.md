# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/bits/wordsize.h

## Purpose

This header defines the mips `__WORDSIZE` macro used by public and internal uClibc headers.

## Important APIs and Data Structures

Macros: `__WORDSIZE`, `__WORDSIZE_TIME64_COMPAT32`.; typedefs: none declared; structs: none declared; function declarations: none declared

## Control Flow

There is no runtime flow; preprocessing selects the pointer/register word size for type and ABI decisions.

## Dependencies

It depends on compiler ABI macros, especially `_MIPS_SZPTR` for MIPS and fixed 32-bit assumptions for smaller ports.

## Integration Points

It integrates with type definitions, structure layouts, large-file behavior, and syscall argument sizing throughout libc.

## Risks

Incorrect word size is globally ABI-breaking because it changes `long`, pointer-related structures, and kernel type selections.

## Test/Build Signals

Build signals are header inclusion and ABI compile tests for 32-bit/64-bit variants. Runtime signals are structure-size compatibility with the kernel.
