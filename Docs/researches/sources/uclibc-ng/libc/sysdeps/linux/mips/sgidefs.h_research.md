# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/sgidefs.h

## Purpose

This header provides MIPS assembler/ABI compatibility definitions used by uClibc and exported architecture headers.

## Important APIs and Data Structures

Macros: `_SGIDEFS_H`, `__ASM_SGIDEFS_H`, `_MIPS_ISA_MIPS1`, `_MIPS_ISA_MIPS2`, `_MIPS_ISA_MIPS3`, `_MIPS_ISA_MIPS4`, `_MIPS_ISA_MIPS5`, `_MIPS_ISA_MIPS32`, `_MIPS_ISA_MIPS64`, `_ABIO32`, `_MIPS_SIM_ABI32`, `_ABIN32`, `_MIPS_SIM_NABI32`, `_ABI64`, `_MIPS_SIM_ABI64`.; typedefs: none declared; structs: none declared; function declarations: none declared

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
