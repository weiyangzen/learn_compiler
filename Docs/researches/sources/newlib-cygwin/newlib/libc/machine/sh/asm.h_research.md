# Research: sources/newlib-cygwin/newlib/libc/machine/sh/asm.h

## Purpose
Provides assembler macros for SuperH libc assembly sources.

## Important APIs/data structures
Defines `_C_LABEL`, `_ASM_LABEL`, `TEXT`, `_ENTRY`, `ENTRY`, `DELAYED_BRANCHES`, `SL`, `SHHI`, and `SHLO`.

## Control flow
No runtime flow. Preprocessor branches handle STDC token concatenation, SH5 text section/alignment rules, delayed branch slot syntax, and endian-specific high/low shift mnemonics.

## Dependencies
Depends on SH architecture macros such as `__SH5__`, `__SHMEDIA__`, `__sh2__`, `__SH4__`, `__SH2A__`, and `__LITTLE_ENDIAN__`.

## Integration points
Included by SH assembly routines to standardize symbol entry declarations, branch-slot handling, and endian-dependent operations.

## Risks
Incorrect macro selection can place code in the wrong section, mis-handle delay slots, or reverse high/low word shifts.

## Test/build signals
Build representative SH2/SH3/SH4/SH5 and endian configurations. Assembly should produce correctly named C symbols and valid delay-slot code.
