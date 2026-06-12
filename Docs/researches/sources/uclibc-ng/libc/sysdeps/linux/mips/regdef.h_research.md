# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/regdef.h

## Purpose

This header provides MIPS assembler/ABI compatibility definitions used by uClibc and exported architecture headers.

## Important APIs and Data Structures

Macros: `_REGDEF_H`.; typedefs: none declared; structs: none declared; function declarations: none declared

## Control Flow

There is no runtime flow. It maps symbolic register or ABI names to assembler/compiler constants for use in assembly and conditional C code.

## Dependencies

It depends on MIPS ABI naming conventions and compiler-provided ABI macros.

## Integration Points

It integrates assembly sources, public compatibility headers, and ABI conditionals across the MIPS sysdeps directory.

## Risks

Wrong aliases or ABI constants break assembly parsing or select the wrong O32/N32/N64 code path.

## Test/Build Signals

Build signals are successful assembly/C preprocessing of MIPS sysdeps. Runtime validation is indirect through all ABI-sensitive startup, syscall, and context tests.
